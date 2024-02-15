### @Entity
Specifies that the class is an entity. This annotation is applied to the entity class.
Example:
```java
...
@Entity
public class Person {
  ...
}
```

### @Table(String name)
Specifies the primary table for the annotated entity.
If no Table annotation is specified for an entity class, the default values apply.
Example:
```java
...
@Table(name = "persons")
public class Person {
  ...
}
```

### @Id
Specifies the primary key of an entity. The field or property to which the Id annotation is applied should be one of the following types: any Java primitive type; any primitive wrapper type; String; java.util.Date; java.sql.Date; java.math.BigDecimal; java.math.BigInteger.
The mapped column for the primary key of the entity is assumed to be the primary key of the primary table. If no Column annotation is specified, the primary key column name is assumed to be the name of the primary key property or field.
Example:
```java
...
public class Person {

  @Id
  private Long id;
  ...
}
```

### @Column(String name)
Specifies the mapped column for a persistent property or field. If no Column annotation is specified, the default values apply.
Example:
```java
...
public class Person {
  ...
  @Column(name = "first_name")
  private String firstName;
  
  @Column(name = "last_name")
  private String lastName;
  
  @Column
  private Integer age;
  ...
}
```

### @OneToMany
Specifies a many-valued association with one-to-many multiplicity.
If the collection is defined using generics to specify the element type, the associated target entity type need not be specified; otherwise the target entity class must be specified. If the relationship is bidirectional, the mappedBy element must be used to specify the relationship field or property of the entity that is the owner of the relationship.
The OneToMany annotation may be used within an embeddable class contained within an entity class to specify a relationship to a collection of entities. If the relationship is bidirectional, the mappedBy element must be used to specify the relationship field or property of the entity that is the owner of the relationship.
When the collection is a java.util.Map, the cascade element and the orphanRemoval element apply to the map value.
Example:
```java
...
public class Person {
  ...
  @OneToMany
  private List<Note> notes = new ArrayList<>();
  ...
}
```

### @ManyToOne
Specifies a single-valued association to another entity class that has many-to-one multiplicity. It is not normally necessary to specify the target entity explicitly since it can usually be inferred from the type of the object being referenced. If the relationship is bidirectional, the non-owning OneToMany entity side must used the mappedBy element to specify the relationship field or property of the entity that is the owner of the relationship.
The ManyToOne annotation may be used within an embeddable class to specify a relationship from the embeddable class to an entity class. If the relationship is bidirectional, the non-owning OneToMany entity side must use the mappedBy element of the OneToMany annotation to specify the relationship field or property of the embeddable field or property on the owning side of the relationship. The dot (".") notation syntax must be used in the mappedBy element to indicate the relationship attribute within the embedded attribute. The value of each identifier used with the dot notation is the name of the respective embedded field or property.
Example:
```java
...
public class Note {
  ...
  @ManyToOne
  private Person person;
  ...
}
```

### @JoinColumn
Specifies a column for joining an entity association or element collection. If the JoinColumn annotation itself is defaulted, a single join column is assumed and the default values apply.
Example:
```java
...
public class Note {
  ...
  @JoinColumn(name = "person_id")
  private Person person;
  ...
}
```

### @DynamicUpdate
Specifies that SQL update statements for the annotated entity are generated dynamically, and only include columns which are actually being updated.
```java
...
@DynamicUpdate
public class Person {
  ...
}
```

### FetchType
Enumeration representing the different fetch types for entity associations.
Uses as parameter in annotations @OneToMany and @ManyToOne.

#### EAGER
Specifies that the associated entity or collection should be eagerly fetched when the owning entity is fetched.

#### LAZY
Specifies that the associated entity or collection should be lazily fetched when the owning entity is fetched.