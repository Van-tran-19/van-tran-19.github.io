---
title: "Persistent Chat Memory with Firestore"
date: 2027-01-01 18:00:00 +0100
categories: [CloudComputing, Databases]
tags: [Firestore, GCP, CloudRun, NoSQL, OLTP, ACID, Transactions, Python, ChatGPT]
toc: true
---
# OLTP storage: make the chat app remember

The goal is to give the Phase-4 chat app a memory that outlives its containers. Build the Firestore data model + a transactional message-send, then redeploy the same chat server with Firestore as its store, and repeat Phase 4's forget-experiment with the opposite result. Phase 6's agent-built stack runs the same server against this same database. 

## Learnings

### **Firestore data model**

Firestore stores data in a strict alternating pattern: Collection → Document → Collection → Document. Collection is a drawer which only holds documents. Document is a file inside that drawer. It stores data as key-value pairs, just like a python dictionary or JSON object: `{id, created_at, message_count}`. 

**What is a sub-collection and why is it use here?** 

Subcollection is a mini-drawer tucked inside a specific document. Each message is its own document inside that subcollection. A single Firestore document has a 1 MB size limit. Putting messages in a subcollection lets a chat grow to thousands of messages without overloading the main session document.

### **ACID and the lost-update anomaly**

ACID is the set of four guarantees databases use to prevent bugs. ACID stands for: 

- Atomicity
- Consistency
- Isolation
- Durability

Lost update is when two messages were sent, but one update was overwritten but the other one. 

### Firestore transactions

A transaction is a protective bubble around a read-modify-write cycle. Here is how Firestore handles traffic jams inside a transaction: 

1. `_apply()` function reads `message_count` and prepares the two writes.
2. When it tries to save (commit), Firestore checks: *"Did anyone else modify this session document while you were working?"*
3. **If no:** Both writes land together atomically.
4. **If yes:** Firestore cancels (aborts) your commit, waits a tiny random fraction of a second, and **automatically retries** `_apply()` from the top using the fresh count.

Because `_apply()` can run more than once during heavy traffic, you should always do your **reads before your writes** inside it.

### Cloud Run revisions

Every time we deploy new code or change a setting (like adding `STORE_BACKEND=firestore`), Cloud Run creates a brand-new, frozen snapshot of the app called a Revision and spins up fresh containers to run it.

Containers are **stateless,** anything stored in their RAM disappears the moment a container is replaced by a new revision or shut down due to inactivity. By moving chat history into Firestore, the data lives outside the containers, so the app remembers conversations even after a full redeploy.

## **Enable Firestore and create the database**

The goal is to enable the Firestore API and a native-mode firestore database in the project. 

```bash
gcloud services enable firestore.googleapis.com
gcloud firestore databases create --location=nam5 --type=firestore-native
```

## **Implement the transaction, run the offline tests**

Let’s set up a clean testing environment and checks the `apply()` code locally before spending time to deploy it to google cloud. 

**Why test offline first?** 

Deploying a container to Cloud Run takes a couple of minutes every time. Testing against `fake_firestore` takes less than a second, costs nothing and tells immediately if they have a bug in the function. 

```python
from __future__ import annotations

import datetime
import random
import time

def _utcnow() -> str:
    return datetime.datetime.now(datetime.timezone.utc).isoformat()

def create_session(db, session_id: str) -> None:
    """Create (or reset) a session document with a zeroed message counter (provided)."""
    db.collection("sessions").document(session_id).set(
        {"id": session_id, "created_at": _utcnow(), "message_count": 0}
    )

def _apply(transaction, session_ref, msg_ref, role: str, text: str, now: str) -> str:
    # 1. Read the session document inside the transaction
    snap = session_ref.get(transaction=transaction)

    # 2. Safely get the current message_count (default to 0 if doc or field is missing)
    data = snap.to_dict() or {}
    count = data.get("message_count", 0)

    # 3. Queue the creation of the new message document
    transaction.set(msg_ref, {"role": role, "text": text, "created_at": now})

    # 4. Queue the counter update on the session document
    transaction.update(session_ref, {"message_count": count + 1})

    # 5. Return the auto-generated ID of the new message
    return msg_ref.id

def run_in_transaction(db, func, *, rounds: int = 6):
    """Run ``func(transaction)`` in a Firestore transaction — works on real + fake (provided).

    Firestore lets only one of two transactions that touch the same document commit; the
    others fail with ``ABORTED: cross-transaction contention`` and must start over. The client
    library retries five times back to back, then gives up with
    ``ValueError("Failed to commit transaction in 5 attempts")``. Twenty threads on one session
    document exceed that easily, so this wraps the library in ``rounds`` further tries with
    exponential backoff and jitter — the standard remedy for contention under optimistic
    concurrency. Every retry re-runs ``func`` from the top, which is why ``_apply`` must contain
    nothing but reads and writes through the transaction object.
    """
    txn = db.transaction()
    if getattr(txn, "_fake", False):
        return func(txn)
    from google.api_core import exceptions as gexc  # imported lazily so offline tests need no GCP deps
    from google.cloud import firestore

    delay = 0.05
    for attempt in range(rounds):
        try:
            return firestore.transactional(func)(txn)
        except (gexc.Aborted, ValueError) as exc:
            gave_up = isinstance(exc, gexc.Aborted) or "Failed to commit transaction" in str(exc)
            if not gave_up or attempt == rounds - 1:
                raise
            time.sleep(delay + random.uniform(0, delay))
            delay = min(delay * 2, 2.0)
            txn = db.transaction()

def send_message(db, session_id: str, role: str, text: str, now: str | None = None) -> str:
    """Atomically append a message to a session and increment its counter. Returns message id."""
    now = now or _utcnow()
    session_ref = db.collection("sessions").document(session_id)
    msg_ref = session_ref.collection("messages").document()
    return run_in_transaction(db, lambda t: _apply(t, session_ref, msg_ref, role, text, now))

def get_session(db, session_id: str) -> dict | None:
    """Return the session document, or None if it doesn't exist (provided)."""
    return db.collection("sessions").document(session_id).get().to_dict()

def list_messages(db, session_id: str) -> list[dict]:
    """Return all messages in a session (provided)."""
    coll = db.collection("sessions").document(session_id).collection("messages")
    return [snap.to_dict() for snap in coll.stream()]
```

The code stores each conversation, every message belonging to that conversation and the total number of messages in each conversation. The database could remember a conversation. 

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r phase-5-firestore/requirements.txt
python -m pytest phase-5-firestore/tests/test_units.py -p autograder.points -q
```

## **Build the Firestore-backed chat image**

During this step, it packages the chat server and the new `firestore_store` python function together into a singe docker image and uploads it to artifact registry. 

```bash
Then, run the build: 
gcloud builds submit . --config=phase-5-firestore/cloudbuild.yaml --substitutions=_IMAGE=$IMAGE
```

Note that `cloudbuild.yaml` is the build orchestrator. Because files live in two different folders, this file tells cloud Build: 

- use the repo root (.) as the startig point
- build the image using the specific Dockerfile located inside firestore
- tag the finished image and push it to artifact registry

## **Redeploy `chat` on the new image and let it reach Firestore**

During this step, we give cloud run server a “keycard” to access firestore and then swapping the new `chat:v2` image without erasing the old settings. 

Let’s first give the chat service permission to use Firestore: 

```bash
SA=$(gcloud run services describe chat --region=$REGION --format='value(spec.template.spec.serviceAccountName)')
if [ -z "$SA" ]; then
  PROJECT_NUM=$(gcloud projects describe $PROJECT --format='value(projectNumber)')
  SA="${PROJECT_NUM}-compute@developer.gserviceaccount.com"
fi
echo "Service Account: $SA"
```

Next, give that robot the `roles/datastore.user` role: 

```bash
gcloud projects add-iam-policy-binding $PROJECT \
  --member="serviceAccount:$SA" \
  --role="roles/datastore.user"
```

We must now update cloud run to the new image v2 image: 

```bash
gcloud run services update chat \
  --image=$IMAGE \
  --region=$REGION
```

## Source

1. **Firestore** data model (collections, documents, subcollections): [https://firebase.google.com/docs/firestore/data-model](https://firebase.google.com/docs/firestore/data-model)
2. **Firestore transactions** (read-modify-write, retries, atomicity): [https://firebase.google.com/docs/firestore/manage-data/transactions](https://firebase.google.com/docs/firestore/manage-data/transactions)
3. **ACID** & the lost-update anomaly: [https://en.wikipedia.org/wiki/ACID](https://en.wikipedia.org/wiki/ACID), [https://en.wikipedia.org/wiki/Write%E2%80%93write_conflict](https://en.wikipedia.org/wiki/Write%E2%80%93write_conflict)
4. **Cloud Run revisions** (why a redeploy gives you fresh containers): [https://cloud.google.com/run/docs/managing/revisions](https://cloud.google.com/run/docs/managing/revisions)
