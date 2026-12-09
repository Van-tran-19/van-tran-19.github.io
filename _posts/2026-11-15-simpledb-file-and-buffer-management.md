---
title: "Exploring SimpleDB: File Management, Buffer Management, and Block I/O Statistics"
date: 2026-11-15 18:00:00 +0200
categories: [Databases, DatabaseSystems]
tags: [SimpleDB, DBMS, Java, BufferManager, FileManager, StorageEngine, DatabaseInternals]
toc: true
---
# SimpleDB

To get started on the Database Systems lab which focuses on modifying the file and buffer management subsystems of SimpleDB (Edward Sciore’s educational Java DBMS). I set up a local development environment on Windows 11 using Ubuntu 24.04 via WSL 2 and Visual Studio Code.

## Installation

SimpleDB uses Gradle 9.1.0, which requires a JDK version between 17 and 25 (with JDK 21 recommended). Before installing anything new, checking `java -version` confirmed that OpenJDK 21 (`21.0.13.1`) was already installed and active on the Ubuntu subsystem.

Rather than working across the slower Windows-to-Linux mount (`/mnt/c/`), I unpacked the starter archive (`DbSys_Lab2.zip`) directly into the native Linux filesystem:

```bash
unzip DbSys_Lab2.zip -d ~/Documents/DbSys_Lab2_work
cd ~/Documents/DbSys_Lab2_work/DbSys_Lab2-student
```

This exposed the core Gradle configuration (`build.gradle.kts`, `settings.gradle.kts`, `gradlew`) alongside the `src/main/java` packages (`simpledb.file`, `simpledb.buffer`, `simpledb.tx`, `simpledb.jdbc`, etc.) and `src/test/java` JUnit test suites.

To verify that compilation and JUnit test execution worked out of the box without relying on a heavy IDE like Eclipse, I granted execution permissions to the Gradle wrapper and ran the existing naive buffer test suite:   

```bash
chmod +x gradlew
./gradlew test
```

Gradle 9.1.0 bootstrapped its wrapper, compiled the Java source files, and executed `TestBufferMgrNaive`, returning `BUILD SUCCESSFUL`.   

### What is Gradle?

Gradle is a build automation tool that handles the project’s compilation, dependency management, testing, and
packaging. It ensures that all required libraries are automatically downloaded and that the project can be built and executed consistently across different systems. In this project, only JUnit is required as an external dependency for running unit and system tests, since all other packages are self-contained within the database source code.

## SimpleDB Architecture

### Introduction to SimpleDB

SimpleDB provides a simplified yet functional environement that allows students to understand the internal structure and basic operations of a DBMS without the complexity of commercial systems. It includes: 

- file management
- basic relational operators
- buffer management
- transaction anagement
- sql front-end
- elementary parallelism

However, SimpleDB omits many advanced features commonly found in commercial database management systems (DBMSs). It lacks advanced query optimization mechanisms, complex relational operators, set operations, integrity constraints, referential integrity controls and other sophisticated functionalities typically offered by full-scale database systems. 

### What does it contains?

It consists of several components that interact to process SQL queries from clients and manage data efficiently: 

- JDBC: Receives requests from the client and passes SQL statements to the Planner.
- Planner: Calls the Parser, determines an execution plan, and passes it to the Query component.
- Parser: Performs syntactic analysis of SQL statements.
- Query: Receives the execution plan and calls the Record component for each table involved.
- Metadata: Manages the schema information of the tables.
- Record: Manages the data blocks containing the records of each table.
- Transaction: Ensures concurrency control and reliability of database operations.
- Buffer: Maintains pages in memory to reduce disk access and improve performance.
- Log: Keeps track of all operations to ensure data reliability and recovery.
- File: Reads and writes pages to disk

**How these components interact?** 

Let’s imagine that a JDBC client submits a SELECT, DELETE, or UPDATE statement written in SQL through the execute Update(...) method.

At first, JDBC receives the SQL request and passes the SQL string to the planner. The planner sends the SQL string to the parser, which extracts the table names and conditions. So the planner builds an execution plan and sends it to the Query component. Then, Query creates a scan for each operation defined in the plan. 

The Record component manages records by understanding their orga into data blocks, and requests specific reads or writes from the transaction component. Then, transaction, if they haven’t concurrency issues, requests buffer to read and write the necessary data. The bffer manager, with the Log, decides wihch read and write operations are actually needed and sends these requests to the file component. Finally the file component reads from or writes to disk, transferring data between disk and memory pages.  

## Practise

I will implement the classes listed below. 

### Block-level access statistics

I will create a class to store block read/write statistics: simpledb.file.BlockStats. The class must store the number of blocks read and written, broken down to file. 

To understand everything for this part, let’s see first some important concepts. 

#### Block vs. Pages (Disk vs. RAM)

A block is a fixed-size chunk of bytes stored permanently on disk inside a specific file. A page is a fixed-size byte buffer in RAM that holds the contents of a single block while the database works on it. Every time data moves between disk and RAM, SimpleDB transfers one whole block at a time, not individual bytes or SQL rows. 

#### Why block I/O is the core cost metrics?

Disk access is orders of magnitude slower than CPU/RAM operations. In database systems, query performance and buffer pool efficiency are measured by counting how many disk blocks had to be **read** or **written**.

Let’s examine the `BlockId.java` : 

```java
package simpledb.file; 

public class BlockId {
   private String filename;
   private int blknum;

   public BlockId(String filename, int blknum) {
      this.filename = filename;
      this.blknum   = blknum;
   }

   public String fileName() {
      return filename;
   }

   public int number() {
      return blknum;
   }
   
   public boolean equals(Object obj) {
      BlockId blk = (BlockId) obj;
      return filename.equals(blk.filename) && blknum == blk.blknum;
   }
   
   public String toString() {
      return "[file " + filename + ", block " + blknum + "]";
   }
   
   public int hashCode() {
      return toString().hashCode();
   }
}
```

**How do I get the String file name out of a blockId object?**

By using filename() 

**What Java data structure(s) let you store a read count and a write count per file name?**

Let’s examine `FileMgr.java`: 

```java
package simpledb.file;

import java.io.*;
import java.util.*;
 
public class FileMgr {
   private File dbDirectory;
   private int blocksize;
   private boolean isNew;
   private Map<String,RandomAccessFile> openFiles = new HashMap<>();

   public FileMgr(File dbDirectory, int blocksize) {
      this.dbDirectory = dbDirectory;
      this.blocksize = blocksize;
      isNew = !dbDirectory.exists();

      // create the directory if the database is new
      if (isNew)
         dbDirectory.mkdirs();

      // remove any leftover temporary tables
      for (String filename : dbDirectory.list())
         if (filename.startsWith("temp"))
         		new File(dbDirectory, filename).delete();
   }

   public synchronized void read(BlockId blk, Page p) {
      try {
         RandomAccessFile f = getFile(blk.fileName());
         f.seek(blk.number() * blocksize);
         f.getChannel().read(p.contents());
      }
      catch (IOException e) {
         throw new RuntimeException("cannot read block " + blk);
      }
   }

   public synchronized void write(BlockId blk, Page p) {
      try {
         RandomAccessFile f = getFile(blk.fileName());
         f.seek(blk.number() * blocksize);
         f.getChannel().write(p.contents());
      }
      catch (IOException e) {
         throw new RuntimeException("cannot write block" + blk);
      }
   }

   public synchronized BlockId append(String filename) {
      int newblknum = length(filename);
      BlockId blk = new BlockId(filename, newblknum);
      byte[] b = new byte[blocksize];
      try {
         RandomAccessFile f = getFile(blk.fileName());
         f.seek(blk.number() * blocksize);
         f.write(b);
      }
      catch (IOException e) {
         throw new RuntimeException("cannot append block" + blk);
      }
      return blk;
   }

   public int length(String filename) {
      try {
         RandomAccessFile f = getFile(filename);
         return (int)(f.length() / blocksize);
      }
      catch (IOException e) {
         throw new RuntimeException("cannot access " + filename);
      }
   }

   public boolean isNew() {
      return isNew;
   }
   
   public int blockSize() {
      return blocksize;
   }

   private RandomAccessFile getFile(String filename) throws IOException {
      RandomAccessFile f = openFiles.get(filename);
      if (f == null) {
         File dbTable = new File(dbDirectory, filename);
         f = new RandomAccessFile(dbTable, "rws");
         openFiles.put(filename, f);
      }
      return f;
   }
}

```

FileMgr performs disk I/O in three places: read(), write() and append(). Let’s modify this file so that it updates statistics when needed, because right now, the worker moves boxes all day without writing anything down. 

Let’s create BlockStats file and implement a class to store block read/write statistics. 

```java
package simpledb.file;

import java.util.HashMap;
import java.util.Map;

public class BlockStats {
    // 1. Fields: how will you store read counts and write counts per filename?
   private Map<String, Integer> reads;
   private Map<String, Integer> writes;
   
   public BlockStats() {
        // 2. Initialize your data structures
        reads = new HashMap<>();
        writes = new HashMap<>();
    }

    public synchronized void logReadBlock(BlockId blk) {
        // 3. Extract the filename from blk and increment its read count
        if (blk != null) {
         return;
        }
        String filename = blk.filename();
        reads.put(filename, reads.getOrDefault(filename, 0) + 1);
    }

    public synchronized void logWrittenBlock(BlockId blk) {
        // 4. Extract the filename from blk and increment its write count
        if (blk != null) {
         return;
        }
        String filename = blk.filename();
        writes.put(filename, writes.getOrDefault(filename, 0) + 1);
    }

    public synchronized void reset() {
        // 5. Clear all stored read and write statistics
        reads.clear();
        writes.clear();
    }

    public synchronized int getReadCount(String fileName) {
        // 6. Return read count for fileName (0 if never read)
        return reads.getOrDefault(filename, 0);
    }

    public synchronized int getWriteCount(String fileName) {
        // 7. Return write count for fileName (0 if never written)
        return writes.getOrDefault(filename, 0);
    }

    public synchronized int getTotalReads() {
        // 8. Sum all read counts across every tracked file
        int total = 0;
        for (int count : reads.values()) {
            total += count;
        }
        return total;
    }

    public synchronized int getTotalWrites() {
        // 9. Sum all write counts across every tracked file
        int total = 0;
        for (int count : writes.values()) {
            total += count;
        }
        return total;
    }

    @Override
    public synchronized String toString() {
        // 10. Format a clear human-readable summary of reads/writes per file and totals
        StringBuilder sb = new StringBuilder();
        sb.append("Block Statistics:\n");
        for (String filename : reads.keySet()) {
            sb.append("File: ").append(filename)
              .append(", Reads: ").append(reads.get(filename))
              .append(", Writes: ").append(writes.get(filename)).append("\n");
        }
        sb.append("Total Reads: ").append(getTotalReads()).append("\n");
        sb.append("Total Writes: ").append(getTotalWrites()).append("\n");
        return sb.toString();
    }
}
```

Let’s modify now `EmbeddedConnection.commit()` . This file holds a reference to SimpleDB db and Transaction current $T_x$, and its commit() method commits the current transaction and immediately opens a new one. 

```java
package simpledb.jdbc.embedded;

import java.sql.SQLException;
import simpledb.server.SimpleDB;
import simpledb.tx.Transaction;
import simpledb.plan.Planner;
import simpledb.jdbc.ConnectionAdapter;

/**
 * The embedded implementation of Connection.
 * @author Edward Sciore
 */

class EmbeddedConnection extends ConnectionAdapter {
   private SimpleDB db;
   private Transaction currentTx;
   private Planner planner;

   /**
    * Creates a connection
    * and begins a new transaction for it.
    * @throws RemoteException
    */
   public EmbeddedConnection(SimpleDB db) {
      this.db = db;
      currentTx = db.newTx();
      planner = db.planner();
   }

   /**
    * Creates a new Statement for this connection.
    */
   public EmbeddedStatement createStatement() throws SQLException {
      return new EmbeddedStatement(this, planner);
   }

   /**
    * Closes the connection by committing the current transaction.
    */
   public void close() throws SQLException {
      currentTx.commit();
   }

   /**
    * Commits the current transaction and begins a new one.
    */
   public void commit() throws SQLException {
      currentTx.commit();
      System.out.println(db.fileMgr().getBlockStats());
      currentTx = db.newTx();
   }

   /**
    * Rolls back the current transaction and begins a new one.
    */
   public void rollback() throws SQLException {
      currentTx.rollback();
      currentTx = db.newTx();
   }

   /**
    * Returns the transaction currently associated with
    * this connection. Not public. Called by other JDBC classes.
    * @return the transaction associated with this connection
    */
   Transaction getTransaction() {  
      return currentTx;
   }
}
```

I modify the commit method to print the block statistics at the commit of every transaction.  

### Buffer Management

In this second part, I inspect BufferMgr and Buffer and map out the complete FIFO and LRU replacement design. I add frame metadata in Buffer, to track when a block enters a frame and when it is last accessed or released. 

## Sources

1. https://simpledb-java.netlify.app/database-design-and-implementation.pdf: chapter 3.5 and 4.5
2. https://www.youtube.com/watch?v=PmxWTTpXNLI&t=419s
3. https://www.youtube.com/watch?v=JUrU_DOq6YM
4. https://www.youtube.com/watch?v=sZ3oX5fktqo
5.  https://www.youtube.com/watch?v=vZm0lHciFsQ
