# Serialize polymorphic objects

Here, we assume that you are using **dynamically allocated pointers**.

In order for the library to be able to deserialize a polymorphic object, we have to use use a convertor and add the implementation of the deserialization function manually. We do not have to write the entire code by hand but we can use the macro `DESERIALIZE_POLYMORPHIC`.

## Example

### Context

Let's say we have 4 classes that we want to serialize:

- `SuperClass` (abstract or not).
- `ClassA`: inherits from `SuperClass`.
- `ClassB`: inherits from `SuperClass` as well.
- `ClassContainer`: stores objects of type `SuperClass` in a vector.

### Super class

As explained [here](Inheritance), we have to use `SERIALIZABLE_POLYMORPHIC`.

```cpp
class SuperClass {
    SERIALIZABLE_POLYMORPHIC(std::string, int);
  public:
    SuperClass(std::string _name = "", int _age = 0)
        : SERIALIZER(name, age), name(_name), age(_age) {}
    /* ... */

  private:
    std::string name;
    int age;
};
```

### Sub classes

As explained [here](Inheritance), we have to use `SERIALIZABLE_SUPER`. The code for `ClassA` and `ClassB` is the same (at least for the serialization part).

```cpp
class ClassA : public SuperClass {
    SERIALIZABLE_SUPER(SuperClass, int, double);
  public:
    ClassA(const std::string &name = "", int age = 0, int _x = 0, double _y = 0)
        : SuperClass(name, age), SERIALIZER(x, y), x(_x), y(_y) {}
    /* ... */

  private:
    int x;
    double y;
};
```

### The convertor

As explained [here](External-Types), we have to use a convertor. This is a class in which we put the macro `CONVERTOR` at the end. In this case, we will use `DESERIALIZE_POLYMORPHIC` to specify the sub-types of `SuperClass`.

```cpp
struct SuperConvertor {
    DESERIALIZE_POLYMORPHIC(SuperClass, ClassA, ClassB);
    CONVERTOR;
};
```

`DESERIALIZE_POLYMORPHIC` is variadic, the first argument is the type of the super class and the rest is the sub-classes.

### Class container

As explained [here](External-Types), we use the macro `SERIALIZABLE_WITH_CONVERTOR` to specify the convertor we use to serialize the class.

```cpp
class ClassContainer {
    SERIALIZABLE_WITH_CONVERTOR(SuperConvertor, std::vector<SuperClass *>);
  public:
    ClassContainer() : SERIALIZER(elements) {}
    ~ClassContainer() { /* must delete the elements ! */ }
    /* ... */

  private:
    std::vector<SuperClass *> elements;
};
```