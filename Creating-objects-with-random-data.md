## Usage
Sometimes when you are writing some you need to instance model objects to use in your tests. But isn't always you need objects with specific data. Maybe you just need an object with not-null fields, or in your test you just care about one of some of the object's properties.

To create a new instance of a class just call `Playdoh.build` method, passing as argument the class you want to instantiate.

Take for instance this `Dummy` class:

```java
public class Dummy {
    private Integer integerValue;
    private String stringValue;

    public Dummy() {}

   //getters and setters
}

```
To create a instance of `Dummy` class:
```java
Dummy dummy = Playdoh.build(Dummy.class);
```

This will create an instance of `Dummy` with a random int value in `integerValue` field and a random String value in `stringValue` field.

Let's say for example that you don't care about the value of `integerValue` but you want the value of `stringValue` to be a specific value, "Foo" for example.

Then you can execute this:

```java
Dummy dummy = Playdoh.builder(Dummy.class)
                .with("stringValue", "test")
                .build();
```

This will create an instance of `Dummy` with a random int value in `integerValue` field and the value "Foo" in `stringValue` field.
