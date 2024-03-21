# Handle inheritance

When there is a super class, the code required is very similar to the [basic case](Simple-Class). However, here we have replace the `SERIALIZABLE` macro with:

- `SERIALIZABLE_POLYMORPHIC` in the super class.
- `SERIALIZABLE_SUPER` in the sub class. This one takes the type of the super class as first parameter (the rest of the argument is still the types of the serialized elements).

## Example

### Super class

Here we use `SERIALIZABLE_POLYMORPHIC` the same way we use `SERIALIZABLE`.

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

### Sub class

Here we use `SERIALIZABLE_SUPER` and the first argument is the type of the super class.

```cpp
class Class : public SuperClass {
    SERIALIZABLE_SUPER(SuperClass, int, double);
  public:
    Class(const std::string &name = "", int age = 0, int _x = 0, double _y = 0)
        : SuperClass(name, age), SERIALIZER(x, y), x(_x), y(_y) {}
    /* ... */

  private:
    int x;
    double y;
};
```