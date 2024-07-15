# Serialize polymorphic objects

Here, we assume that you are using **pointers**, **shared_ptr** or **unique_ptr**.

In order for the library to be able to deserialize a polymorphic object, we have to use use a convertor and add the implementation of the deserialization function manually. We do not have to write the entire code by hand; we can use the macro `HANDLE_POLYMORPHIC`.

## Example

### Context

Let's say we have 4 classes that we want to serialize:

- `SuperClass` (abstract or not).
- `ClassA`: inherits from `SuperClass`.
- `ClassB`: inherits from `SuperClass` as well.
- `ClassContainer`: stores objects of type `SuperClass` in a vector.

### Super class

As explained [here](Inheritance), we have to use `SERIALIZABLE_POLYMORPHIC` in the mother class.

```cpp
class SuperClass {
    SERIALIZABLE_POLYMORPHIC(std::string, int);
  public:
    SuperClass(std::string name = "", int age = 0)
        : SERIALIZER(name_, age_), name_(name), age_(age) {}
    /* ... */

  private:
    std::string name_;
    int age_;
};
```

### Sub classes

As explained [here](Inheritance), we have to use `SERIALIZABLE_SUPER` to call the serialization functions of the mother class. The code for `ClassA` and `ClassB` is the same (at least for the serialization part).

```cpp
class ClassA : public SuperClass {
    SERIALIZABLE_SUPER(SuperClass, int, double);
  public:
    ClassA(const std::string &name = "", int age = 0, int x = 0, double y = 0)
        : SuperClass(name, age), SERIALIZER(x_, y_), x_(x), y_(y) {}
    /* ... */

  private:
    int x_;
    double y_;
};
```

### The convertor

To handle polymorphism, we have to use a convertor. As explained [here](External-Types), this is a class that inherits from `serializer::Convertor</* new types */>`. We can specify the template parameters of the convertor manually or use the `POLYMORPHIC_TYPE` macro. This macro just expends into `SuperClass*, std::shared_ptr<SuperClass>, std::unique_ptr<SuperClass>` so we can serialize all the supported pointers. Then we use `HANDLE_POLYMORPHIC` in the convertor and we specify the sub-types of `SuperClass`.

```cpp
struct SuperConvertor : serializer::Convertor<POLYMORPHIC_TYPE(SuperClass)> {
    HANDLE_POLYMORPHIC(SuperClass, ClassA, ClassB);
};
```

`HANDLE_POLYMORPHIC` is a variadic macro function. Its first argument is the type of the super class and the rest is the list of the sub-classes.

### Class container

As explained [here](External-Types), we use the macro `SERIALIZABLE_WITH_CONVERTOR` to specify the convertor we use to serialize the class.

```cpp
class ClassContainer {
    SERIALIZABLE_WITH_CONVERTOR(SuperConvertor, std::vector<SuperClass *>);
  public:
    ClassContainer() : SERIALIZER(elements_) {}
    ~ClassContainer() { /* must delete the elements ! */ }
    /* ... */

  private:
    std::vector<SuperClass *> elements_;
};
```