## CRUD Operations

### Create (Save)
To store an entity in the database, use the persist method of objects of the Session class.
The entity must be marked with all the necessary annotations (see the documentation). After saving the entity in the database, the method also "fills" the identifier field (id) and adds this entity to the context. If such an entity already exists in the context, it is not saved.
Code examples:
```java
Person person = new Person();
person.setName("Biber")
person.setAge(20)
session.persist(person);
```