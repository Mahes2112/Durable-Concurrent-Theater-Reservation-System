# 🎭 Theater Booking System

A console-based, concurrency-safe theater seat booking system built in pure Java. Demonstrates backend fundamentals — database-level locking, durable persistence, and clean layered architecture — without REST or frontend overhead.

---

## 🎯 Objective

Simulate a real-world seat booking system that:

- Prevents double booking under concurrent load
- Handles multiple simultaneous users safely
- Ensures data consistency via database transactions
- Persists data across application restarts
- Follows a clean, interview-ready layered architecture

---

## 🏗 Architecture

```
com.theaterbooking
│
├── config
│   └── DatabaseConfig.java       # DB connection & schema setup
│
├── model
│   ├── Seat.java                  # Seat domain entity
│   └── Booking.java               # Booking domain entity
│
├── repository
│   ├── SeatRepository.java        # Seat DB access logic
│   └── BookingRepository.java     # Booking DB access logic
│
├── service
│   └── BookingService.java        # Business logic & transaction handling
│
└── Main.java                      # Thread pool simulation runner
```

| Layer        | Responsibility                              |
|-------------|----------------------------------------------|
| `config`    | Database connection and schema initialization |
| `model`     | Domain entity definitions                    |
| `repository`| Raw database access (JDBC queries)           |
| `service`   | Business rules, transactions, locking        |
| `Main`      | Concurrency simulation via thread pool       |

---

## 💾 Database

**Engine:** H2 Embedded (file mode)

**Connection string:**
```
jdbc:h2:file:./data/theaterdb;AUTO_SERVER=TRUE
```

**Tables:**

`seats`
| Column | Type            | Notes              |
|--------|-----------------|--------------------|
| id     | INT PRIMARY KEY |                    |
| status | VARCHAR         | `AVAILABLE` / `BOOKED` |

`bookings`
| Column  | Type               | Notes                  |
|---------|--------------------|------------------------|
| id      | IDENTITY PRIMARY KEY |                      |
| user_id | INT                |                        |
| seat_id | INT                | UNIQUE constraint recommended |

Data is written to `./data/theaterdb.mv.db` and survives application restarts.

---

## 🔐 Concurrency Strategy

This system intentionally avoids:

- `synchronized` blocks
- In-memory locks (`ReentrantLock`, etc.)
- Distributed lock managers

Instead, it relies entirely on **database-level guarantees**:

- `SELECT ... FOR UPDATE` — acquires a row-level lock
- Explicit transactions with `setAutoCommit(false)`
- `commit()` on success, `rollback()` on failure

This means only one thread can hold a lock on a given seat row at a time — preventing double booking without any JVM-level coordination.

### ⚠️ Critical Implementation Requirements

For the concurrency strategy to work correctly, every booking transaction **must** follow this pattern:

```java
try {
    conn.setAutoCommit(false);           // ← mandatory, disables auto-commit
    // SELECT ... FOR UPDATE
    // check status in DB, not in memory
    // UPDATE seat status
    // INSERT booking record
    conn.commit();
} catch (Exception e) {
    conn.rollback();                     // ← mandatory, releases locks
    throw e;
} finally {
    conn.setAutoCommit(true);
    conn.close();                        // ← use try-with-resources instead
}
```

Missing any of these steps will silently break concurrency safety.

---

## 🧵 Thread Simulation

Concurrency is simulated in `Main.java` using a `ThreadPoolExecutor`. Multiple threads attempt to book the same seat simultaneously to validate that the locking strategy holds.

**Required shutdown pattern:**
```java
executor.shutdown();
executor.awaitTermination(30, TimeUnit.SECONDS);
```

Without `awaitTermination`, the main thread may exit before all booking threads complete.

---

## 🚀 How To Run

### Prerequisites

- Java 17+
- H2 JAR on the classpath (or added via Maven/Gradle)

### Steps

1. Clone or download the project
2. Add the H2 dependency:
   - **Maven:** `com.h2database:h2:2.x.x`
   - **Manual:** Download `h2-*.jar` from [h2database.com](https://h2database.com)
3. Compile all `.java` files
4. Run `Main.java`
5. Observe concurrent booking output in the console

The database file will be created at:
```
./data/theaterdb.mv.db
```

Restart the application — all previously booked seats will be preserved.

---

## 🧠 Design Decisions

### Why No REST?
This project focuses on concurrency control and transaction handling. Adding a REST layer would shift focus to HTTP plumbing and framework configuration — irrelevant to the core learning objectives.

### Why Database-Level Locking?
JVM locks (`synchronized`, `ReentrantLock`) only work within a single JVM process. Database row locks work across threads, processes, and in principle across servers — making them the correct tool for booking systems in production.

### Why H2?
- Zero setup, embedded in the JVM
- File-mode persistence (data survives restarts)
- Supports `SELECT FOR UPDATE` and full ACID transactions
- Easy to swap for PostgreSQL or MySQL in production

---

## 🔄 Possible Improvements

- Replace raw seat status strings with a `SeatStatus` enum
- Add a custom exception hierarchy (`SeatUnavailableException`, etc.)
- Implement deadlock-safe retry logic with exponential backoff
- Configure explicit isolation levels (`SERIALIZABLE` vs `READ_COMMITTED`)
- Add a connection pool (HikariCP) to replace single-connection management
- Introduce structured logging (SLF4J + Logback)
- Add a unique DB constraint on `bookings.seat_id` as a hard safety net
- Convert to a Maven project for dependency management
- Add benchmarking and booking statistics output
- Simulate crash recovery by killing the process mid-transaction

---

## 🎓 Interview Talking Points

| Topic | What to Cover |
|-------|--------------|
| JVM vs DB locking | JVM locks are per-process; DB locks are durable and cross-process |
| `SELECT FOR UPDATE` | Acquires a row lock that blocks other transactions until commit/rollback |
| `setAutoCommit(false)` | Required — without it, locks are released immediately after each statement |
| Atomicity | INSERT + UPDATE either both succeed (commit) or both fail (rollback) |
| Isolation levels | `READ_COMMITTED` prevents dirty reads; `SERIALIZABLE` prevents phantoms |
| Durability | H2 file mode writes commits to disk; data survives JVM crashes |
| TOCTOU race | Checking status in Java after fetching is unsafe — the lock must be the check |

---

## 📌 Summary

This project demonstrates:

- **Real concurrency handling** — database row-level locking under thread pool load
- **Clean architecture** — strict separation between config, model, repository, service, and runner
- **Durable persistence** — H2 file mode with ACID-compliant transactions
- **Production-style patterns** — explicit transactions, rollback handling, connection management

Ideal for backend and system design interview preparation.

---

## 📄 License

MIT — free to use, modify, and share.
