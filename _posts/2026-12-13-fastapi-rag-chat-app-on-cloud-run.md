---
title: "Building a RAG-Powered Chat Application with FastAPI, BigQuery, and Cloud Run"
date: 2026-12-13 18:00:00 +0200
categories: [CloudComputing, ArtificialIntelligence]
tags: [RAG, FastAPI, CloudRun, BigQuery, LLM, GPT, RetrievalAugmentedGeneration, GCP, CloudStorage]
toc: true
---
# Inference + RAG-powered chat app

AT this step of the project, the AI use case becomes real. Deploy a chat app that retrieves context from the RAG (phase 3), generates with the phase 2 model, and serves a browser UI, all on the free tier. 

Let’s build today a FastAPI chat server that on each request: 

1. retrieves the top-k TF-IDF documents for the query from BigQuery
2. builds a RAG prompt preprending that context
3. generates a reply with the phase 2 weights, via NumPy inference, loaded from the public model URL
4. records both turns in the server’s store, which is a dit in the container’s memory. 

Finally, I build a chat UI hosted as a cloud storage static site, with a load history button that asks the server what it remembers of a session. 

## Learning

### **Container instance lifecycle**

A container instance is a temporary computer that runs app when people use it. It goes through: 

- Startup (cold start): when the first request arrives and no runnign instance is available,  cloud run creates a new instance.
- Handling requests: Once the app is running, the instance begins serving HTTP requests.
- Idle state (waiting): after all requests have been completed, the instance becomes idle.
- Shutdown: eventually, cloud run may decide the idle instance is no longer needed, or it may replace it during a new deployment.

#### Revisions

A revision in a saved version of the app. It contains: 

- the exact container image being used
- config settings

Once a revision is created, it’s permanent and unchangeable. 

**How traffic is routed?** 

By default, Cloud Run sends **100% of user requests** to the newest healthy revision.

### FastAPI and RAG

RAG is the brain trick that helps the small AI model answer using real facts, and FastAPI is the web bridge that lets the browser talk to python code over the internet. RAG is useful because I never have to retrain the model when information changes. If I add new documents to BigQuery, the model immediately uses them on the very next question.  

FastAPI is as a waiter in a restaurant. The browser UI is the customer placing an order, FastAPI is the waiter who takes the order, checks that nothing is missing, carries it to the kithen and brings the food back. RAG + Numpy code is the kitchen. 

## Practise

### Enable the APIs

Let’s first enable the APIs. 

```bash
gcloud services enable \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com \
  bigquery.googleapis.com
```

### **Implement the RAG helpers and run the unit tests**

To understand what happens, I must get the entire ecosystem first. In this lab, they have many different python function: server, retrieval, rag, infer and store. 

The python file `rag` has two functions: `rank_topk()` and `build_rag_prompt()` . `rank_topk()` adds up the points for each document and return the top k document IDs. 

```python
def rank_topk(tfidf_rows: list[tuple[str, int, float]], k: int = 3) -> list[int]:
    scores: dict[int, float] = {}
    #scoreboard with doc_id: total_score
    for _term, doc_id, tfidf in tfidf_rows:
        scores[doc_id] = scores.get(doc_id, 0.0) + tfidf

    ranked_ids = sorted(scores.keys(), key=lambda doc_id: (-scores[doc_id], doc_id))
    return ranked_ids[: max(0, k)]
```

The python file `build_rag_prompt` glues text that has been fetched by `load_corpus()` and where the winning doc_id have been picked by `rank_topk()`.  

```python
def build_rag_prompt(query: str, context_texts: list[str]) -> str:
    if context_texts:
        context_section = "Context:\n" + "\n\n".join(context_texts)
    else:
        context_section = "Context:"
    return f"{context_section}\n\nUser: {query}\nAssistant:"
```

Now, let’s explore the python function `server` : 

```python
"""FastAPI chat server — RAG + tiny-GPT inference + a pluggable turn store (provided).

On each ``/chat`` request: retrieve the top-k TF-IDF docs from BigQuery (Phase 3), build a RAG
prompt (your ``rag.build_rag_prompt``), generate with the Phase-2 weights (NumPy inference),
and record both turns in the store. ``/sessions/{id}/messages`` reads a session back — in
Phase 4 from this instance's memory, in Phase 5 from Firestore.

Environment variables (set at deploy time — see TASKS.md):
    MODEL_URL       public URL of your Phase-2 model.safetensors
    BQ_TABLE        your Phase-3 BigQuery table, e.g. project.eurecomgpt.tfidf
    STORE_BACKEND   memory (default, Phase 4) | firestore (Phase 5)
 
Every response carries ``instance`` — an id minted when this process started. Watch it: when it
changes between two requests, you are talking to a different container, and anything the old
one kept in memory is gone.
"""

from __future__ import annotations

import os
import urllib.request
import uuid
from pathlib import Path

from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import FileResponse
from pydantic import BaseModel

import infer
import retrieval
import store
from rag import build_rag_prompt

app = FastAPI(title="eurecomgpt-chat")

# The UI is served from a DIFFERENT origin (storage.googleapis.com) than this API (*.run.app),
# so the browser sends a CORS preflight before every POST /chat. Without these headers the
# preflight fails and the UI shows "Failed to fetch" while curl works fine. Public API, any
# origin may call it — same policy as --allow-unauthenticated.
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])

INSTANCE = uuid.uuid4().hex[:8]     # one per process: new container => new id
UI_FILE = Path(__file__).resolve().parent / "ui" / "index.html"   # present locally, not in the image

_weights = None
_bq = None
_store = None

def weights():
    global _weights
    if _weights is None:
        data = urllib.request.urlopen(os.environ["MODEL_URL"], timeout=60).read()
        _weights = infer.load_weights(data)
    return _weights

def bq():
    global _bq
    if _bq is None:
        from google.cloud import bigquery

        _bq = bigquery.Client()
    return _bq

def turns():
    global _store
    if _store is None:
        _store = store.make_store()
    return _store

class ChatIn(BaseModel):
    session_id: str
    message: str

@app.get("/")
def root():
    """Serve the chat UI when running from the source tree (local testing in Cloud Shell).

    In the deployed image ``ui/`` is not copied — the UI lives on Cloud Storage — so this
    answers with a pointer instead.
    """
    if UI_FILE.exists():
        return FileResponse(UI_FILE)
    return {"service": "eurecomgpt-chat", "ui": "hosted on Cloud Storage (Task 6)", "try": "/health"}

@app.get("/health")   # not /healthz: Cloud Run's front end intercepts that path and answers 404 itself
def health():
    return {"status": "ok", "store": os.environ.get("STORE_BACKEND", "memory"), "instance": INSTANCE}

@app.post("/chat")
def chat(inp: ChatIn):
    retrieved = retrieval.retrieve(bq(), os.environ["BQ_TABLE"], inp.message, k=3)
    context = [text for _doc_id, text in retrieved]
    prompt = build_rag_prompt(inp.message, context)
    reply = infer.generate(weights(), prompt, max_new_tokens=80)

    s = turns()
    s.ensure_session(inp.session_id)
    s.store_turn(inp.session_id, "user", inp.message)
    s.store_turn(inp.session_id, "assistant", reply)

    return {
        "reply": reply,
        "retrieved": [doc_id for doc_id, _text in retrieved],
        "prompt_chars": len(prompt),
        "store": s.name,
        "instance": INSTANCE,
    }

@app.get("/sessions/{session_id}/messages")
def history(session_id: str):
    s = turns()
    session = s.get_session(session_id)
    if session is None:
        # Unknown here. In Phase 4 that also happens to every session the PREVIOUS instance knew.
        raise HTTPException(status_code=404, detail=f"no session {session_id!r} in the {s.name} store")
    return {
        "session_id": session_id,
        "message_count": session.get("message_count", 0),
        "messages": s.list_messages(session_id),
        "store": s.name,
        "instance": INSTANCE,
    }

```

It receives HTTP requests from the browser UI, runs the RAG and NumPy inference pipeline, saves the conversation in container RAM and sends JSON back to the browser. 

Let’s also explore the python function `store`: 

```python
"""Where chat turns live (provided). Two backends behind one interface.

Phase 4 ships **only the in-memory backend**: turns are kept in a Python dict inside the
running container. That is deliberately the wrong place — the dict dies with the instance,
Cloud Run scales to zero when idle, and two instances never share it — and Phase 4's last task
makes you watch the history vanish. Phase 5 fixes it with the **Firestore backend**, wired to
the ``firestore_store`` module *you* write there (its transactional ``send_message``).

Selected at deploy time with the ``STORE_BACKEND`` environment variable:
    memory      (default) this container's RAM — Phase 4
    firestore   Firestore via firestore_store.py — Phase 5 (module present only in that image)

Every backend offers the same four calls, so ``server.py`` does not care which one it has.
"""

from __future__ import annotations

import datetime
import os

def _utcnow() -> str:
    return datetime.datetime.now(datetime.timezone.utc).isoformat()

class MemoryStore:
    """Per-instance dict. Fast, simple, and gone the moment the instance is."""

    name = "memory"

    def __init__(self):
        self._sessions: dict[str, dict] = {}

    def ensure_session(self, session_id: str) -> None:
        self._sessions.setdefault(
            session_id, {"id": session_id, "created_at": _utcnow(), "message_count": 0, "messages": []})

    def store_turn(self, session_id: str, role: str, text: str) -> None:
        self.ensure_session(session_id)
        s = self._sessions[session_id]
        s["messages"].append({"role": role, "text": text, "created_at": _utcnow()})
        s["message_count"] += 1

    def get_session(self, session_id: str) -> dict | None:
        s = self._sessions.get(session_id)
        return None if s is None else {k: v for k, v in s.items() if k != "messages"}

    def list_messages(self, session_id: str) -> list[dict]:
        return list(self._sessions.get(session_id, {}).get("messages", []))

class FirestoreStore:
    """Firestore, through the Phase-5 ``firestore_store`` module (your transaction)."""

    name = "firestore"

    def __init__(self):
        from google.cloud import firestore

        import firestore_store  # Phase 5 — copied into the image by phase-5-firestore/Dockerfile

        self._fs = firestore_store
        self._db = firestore.Client()

    def ensure_session(self, session_id: str) -> None:
        if self._fs.get_session(self._db, session_id) is None:
            self._fs.create_session(self._db, session_id)

    def store_turn(self, session_id: str, role: str, text: str) -> None:
        self._fs.send_message(self._db, session_id, role, text)   # atomic append + counter bump

    def get_session(self, session_id: str) -> dict | None:
        return self._fs.get_session(self._db, session_id)

    def list_messages(self, session_id: str) -> list[dict]:
        msgs = self._fs.list_messages(self._db, session_id)
        return sorted(msgs, key=lambda m: m.get("created_at", ""))

def make_store():
    backend = os.environ.get("STORE_BACKEND", "memory").lower()
    if backend == "firestore":
        return FirestoreStore()
    if backend == "memory":
        return MemoryStore()
    raise ValueError(f"STORE_BACKEND must be 'memory' or 'firestore', got {backend!r}")

```

`store.py` implements a **pluggable storage layer**: it gives `server.py` two different places to save chat history temporary container RAM in Phase 4 (`MemoryStore`) or a permanent cloud database in Phase 5 (`FirestoreStore`)—behind the exact same four Python methods. 

### **Build the chat image and push it**

Build and push the container image to artifact registry: 

```bash
gcloud builds submit --tag "$IMAGE" phase-4-chat-app
```

Let’s verify the image was pushed: 

```bash
gcloud artifacts docker images list "${REGION}-docker.pkg.dev/${PROJECT_ID}/eurecomgpt"
#output
Listing items under project project-54f8e752-5266-4cfd-9ff, location us-central1, repository eurecomgpt.

IMAGE: us-central1-docker.pkg.dev/project-54f8e752-5266-4cfd-9ff/eurecomgpt/chat
DIGEST: sha256:c7f2f04453e71de152b638c192b193acd3d4417c59b3310b1ff40f25f06a791e
CREATE_TIME: 2026-12-13T10:02:32
UPDATE_TIME: 2026-12-13T10:02:32
SIZE: 92642311

IMAGE: us-central1-docker.pkg.dev/project-54f8e752-5266-4cfd-9ff/eurecomgpt/echo-bot
DIGEST: sha256:7fb2e52d7bcf48b1b620a22fd69c9c6b91a9b60c0078180660655036e531c500
CREATE_TIME: 2026-10-28T10:25:01
UPDATE_TIME: 2026-10-28T10:25:01
SIZE: 48984737

IMAGE: us-central1-docker.pkg.dev/project-54f8e752-5266-4cfd-9ff/eurecomgpt/echo-bot
DIGEST: sha256:bd5ff13133d341d398fd2ce375688f23acafd0494f0118fb53ec995699f57d19
CREATE_TIME: 2026-10-28T10:25:02
UPDATE_TIME: 2026-10-28T10:25:02
SIZE: None

IMAGE: us-central1-docker.pkg.dev/project-54f8e752-5266-4cfd-9ff/eurecomgpt/echo-bot
DIGEST: sha256:d64b843a7fdad38b637aa157f1330b6aff37e5d81de564639334db9dcdba6c34
CREATE_TIME: 2026-10-28T10:25:01
UPDATE_TIME: 2026-10-28T10:25:01
SIZE: 1650
```

### **Deploy to Cloud Run and grant it data access**

The next step is to deploy a public cloud run named `chat` in  `$REGION`, scaling to 0, with 1GiB of memory on port 8080, and with `MODEL_URL` and `BQ_TABLE` set as environment variables. Its service account must be able to run BigQuery jobs and read BigQuery data, otherwise `/chat`returns 500. 

```bash
gcloud run deploy chat \
  --image "$IMAGE" \
  --region "$REGION" \
  --allow-unauthenticated \
  --min-instances 0 \
  --memory 1Gi \
  --port 8080 \
  --set-env-vars "MODEL_URL=${MODEL_URL},BQ_TABLE=${BQ_TABLE}"

export CHAT_URL=$(gcloud run services describe chat --region "$REGION" --format="value(status.url)")
echo "$CHAT_URL"
#output
export CHAT_URL=$(gcloud run services describe chat --region "$REGION" --format="value(status.url)")
echo "$CHAT_URL"
Deploying container to Cloud Run service [chat] in project [project-54f8e752-5266-4cfd-9ff] region [us-central1]
OK Deploying new service... Done.                                                                                                                              
  OK Creating Revision...                                                                                                                                      
  OK Routing traffic...                                                                                                                                        
  OK Setting IAM Policy...                                                                                                                                     
Done.                                                                                                                                                          
Service [chat] revision [chat-00001-8wd] has been deployed and is serving 100 percent of traffic.
Service URL: https://chat-89248238899.us-central1.run.app
https://chat-kpphvy3b6a-uc.a.run.app
```

Grant BigQuery permissions to Cloud Run’s runtime service account: 

```bash
SA=$(gcloud run services describe chat --region "$REGION" --format="value(spec.template.spec.serviceAccountName)")
SA="${SA:-89248238899-compute@developer.gserviceaccount.com}"
echo "Service account: $SA"

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${SA}" \
  --role="roles/bigquery.jobUser"

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${SA}" \
  --role="roles/bigquery.dataViewer"
```

and finally test /chat against the live `*.run.app`  URL: 

```bash
curl -s -X POST "$CHAT_URL/chat" \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"cli","message":"love and the king"}'
#output
{"reply":" be this wo thy time arms your gentleming me,\nBut thy farther and duke with true","retrieved":[45,33,3],"prompt_chars":3567,"store":"memory","instanc
```

It’s working end to end. 

### **Tighten it with a custom least-privilege role**

Replacing `roles/bigquery.dataViewer` with a custom IAM role applies the **principle of least privilege**: your Cloud Run service keeps only the two permissions needed to query rows (`bigquery.tables.get` to inspect the table schema/metadata and `bigquery.tables.getData` to read its rows), while `roles/bigquery.jobUser` stays bound so it can still submit query jobs.

First, export PROJECT, CR_SA, and CHAT_URL in the shell: 

```bash
export PROJECT="project-54f8e752-5266-4cfd-9ff"
export REGION="us-central1"
export CR_SA="89248238899-compute@developer.gserviceaccount.com"
export CHAT_URL=$(gcloud run services describe chat --region "$REGION" --format="value(status.url)")
```

Then, create the custom role chatBigQueryReader: 

```bash
gcloud iam roles create chatBigQueryReader --project="$PROJECT" \
  --title="Chat BigQuery Reader" \
  --permissions=bigquery.tables.get,bigquery.tables.getData \
  --stage=GA
```

Then, swap the IAM bindings on the cloud run service account: 

```bash
gcloud projects add-iam-policy-binding "$PROJECT" \
  --member="serviceAccount:$CR_SA" \
  --role="projects/$PROJECT/roles/chatBigQueryReader"

gcloud projects remove-iam-policy-binding "$PROJECT" \
  --member="serviceAccount:$CR_SA" \
  --role="roles/bigquery.dataViewer"
```

Finally, verify the /chat still answers: 

```bash
curl -s -X POST "$CHAT_URL/chat" \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"cli","message":"love and the king"}'
#output
{"reply":" be this wo thy time arms your gentleming me,\nBut thy farther and duke with true","retrieved":[45,33,3],"prompt_chars":3567,"store":"memory","instanc
e":"a4375c11"}
```

According to the answer, the least privilege role swap succeeded. 

### **Host the chat UI on Cloud Storage**

Now, let’s set `index.html`  to serve publicly from the `$BUCKET`, so that `https://storage.googleapis.com/$BUCKET/index.html` opens in a browser. The bucket is already public from the previous phase. 

First, I upload `index` and prints both URLs: 

```bash
export BUCKET="project-54f8e752-5266-4cfd-9ff-eurecomgpt"
export REGION="us-central1"
export CHAT_URL=$(gcloud run services describe chat --region "$REGION" --format="value(status.url)")

gcloud storage cp phase-4-chat-app/ui/index.html "gs://${BUCKET}/index.html"

echo "UI URL:   https://storage.googleapis.com/${BUCKET}/index.html"
echo "CHAT_URL: ${CHAT_URL}"
#output
Copying file://phase-4-chat-app/ui/index.html to gs://project-54f8e752-5266-4cfd-9ff-eurecomgpt/index.html
  Completed files 1/1 | 4.3kiB/4.3kiB                                                                                                                          
UI URL:   https://storage.googleapis.com/project-54f8e752-5266-4cfd-9ff-eurecomgpt/index.html
CHAT_URL: https://chat-kpphvy3b6a-uc.a.run.app
```

By checking the URL: 

<img width="467" height="388" alt="image" src="https://github.com/user-attachments/assets/3bcda6f2-6d1a-4014-81a9-6d3449364622" />

## Source

1. [https://cloud.google.com/run/docs](https://cloud.google.com/run/docs) 
2.  [https://fastapi.tiangolo.com/](https://fastapi.tiangolo.com/)
3. https://cloud.google.com/use-cases/retrieval-augmented-generation
4. https://cloud.google.com/bigquery/docs/reference/libraries
5. https://cloud.google.com/storage/docs/hosting-static-website
6. https://cloud.google.com/bigquery/docs/reference/libraries
