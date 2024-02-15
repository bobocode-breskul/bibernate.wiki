### Create (session.persist)
To store an entity in the database, use the persist method of objects of the Session class. The method takes an entity as input.
The entity must be marked with all the necessary annotations (see the documentation). After saving the entity in the database, the method also "fills" the identifier field (id) and adds this entity to the context. If such an entity already exists in the context, it is not saved.
Example:
```java
Person person = new Person();
person.setName("Biber")
person.setAge(20)
session.persist(person);
```

### Read (session.findById)
To get an entity from the database by its identifier, use the findById method of objects of the Session class.
The method takes as input the entity class and the id value and returns the found entity. If the desired entity is in the context, then the entity from the context is returned, otherwise a query to the database is made.
You can also use an overloaded version of the method that accepts an additional LockType parameter (possible values are PESSIMISTIC_READ, PESSIMISTIC_WRITE), which allows you to use an appropriate locking strategy at the database level.
Examples:
```java
Person person = session.findById(Person.class, 1L);
```
```java
Person person = session.findById(Person.class, 1L, LockType.PESSIMISTIC_READ);
```