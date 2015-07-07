# Creating objects with Fixtures

## Usage

When creating objects based on figure files Playdoh will look for a **.yml** file with the name of its the class (in snake_case). For example, to create an instance of a **MailData** object you must have a **mail_data.yml** on your class-path. A fixture file must be a [valid yaml file](http://yaml.org/spec/).

Within the fixture file you could place more than one definition of data for different instances of the correspondent object. You specify which one of the data should be use in the **Playdoh.build** method. For example:

**Fixture file with multiple user definitions**

```yaml
aUser:
  name: Lucas Saldanha
  email: lucas@example.com
  age: 123

anotherUser:
  name: Abdi Abidu
  email: aa@example.com
  age: 999
```

**Creating one instance of each user**
```java
User user = Playdoh.build(User.class, "aUser");
User user = Playdoh.build(User.class, "anotherUser");
```

Below there are some examples of fixture files for a variety of objects.

## Object/Fixture examples

### Simple model object
**Class**

```java
public class User {

    private String name;
    private String email;
    private int age;
    ...
```

**Fixture**

```yaml
aUser:
  name: Lucas Saldanha
  email: lucas@example.com
  age: 123
```

### Object with inheritance
**Parent Class**

```java
public class Dummy {
    private Integer integerValue;
    private String stringValue;
    private NestedDummy nestedDummy;
    ...
```

**Nested Class**
```java
public class NestedDummy {
    private int intValue;
    private String stringValue;
    ...
```

**Fixture**

```yaml
dummy1:
  integerValue: 123
  stringValue: abc
  nestedDummy:
    intValue: 321
    stringValue: xyz
```

### Object with Set, List or Array
> _**TODO**: explain the interface resolver_

**Class**

```java
public class ObjectWithCollection {
    private Collection collection;    //or Set, List, Array...
    ...
```

**Fixture**

```yaml
collection1:
  collection:
    - string1
    - string2
    - string3
```

### Object with Map

**Class**

```java
public class ObjectWithMap {
    private Map map;
    ...
```

**Fixture**

```yaml
map1:
  map:
    key1: value1
    key2: value2
    key3: value3
```

### Object with Enum

**Enum**
```java
public enum AnEnum {
    X, Y
}
```

**Class**

```java
public class ObjectWithEnum {
    private AnEnum anEnum;
    ...
```

**Fixture**

```yaml
enum1:
  anEnum: X
```