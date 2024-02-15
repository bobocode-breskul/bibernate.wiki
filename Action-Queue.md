## Action Queue

### Overview
The Action Queue in Bibernate is designed to manage the order of database operations (inserts, updates, deletes) efficiently. It optimizes the execution sequence of these operations to ensure data integrity and improve transaction performance.

### How It Works
- During a session, database operations are queued in the Action Queue.
- Bibernate sorts these operations to maintain data integrity and optimize execution order.
- The sorting considers dependencies between operations, aiming to minimize database constraint violations and improve performance.

### Benefits
- **Data Integrity:** Guarantees the correct order of operations, preserving database consistency.
- **Optimized Performance:** Enhances transaction performance by reducing the likelihood of database deadlocks and optimizing the execution order.
- **Automated Management:** Simplifies the process of managing database operations, allowing developers to focus on business logic.