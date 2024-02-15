![bibernate-architecture drawio](https://github.com/bobocode-breskul/bibernate/assets/5175862/24aa37d0-4981-41be-990e-900363342c99)


SessionFactory: A factory for Session objects, usually created at application start-up.
Session: Represents a single-threaded unit of work with the database.
Transaction: Represents a transaction in the context of the Session, often used to ensure data integrity and consistency.
GenericDao: A data access object that provides an abstraction over the storage, retrieval, and search of objects of a specific type from the database.
PersistenceContext: Manages the state of entities inside a transaction.