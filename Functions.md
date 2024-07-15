# Running functions during the serialization

It is now possible to run functions during the serialization and the deserialization. The function should be specified in the type list of the `SERIALIZABLE` macro and given to the serializer.

The type of the function is `serializer::function_t`. This function takes as parameter a `serializer::Phase` and a `std::string_view const&`. The phase is an enum with 2 fields:
- `Serialization`
- `Deserialization`
It should be used to choose whether the code should be run during the serialization, deserialization or both.

The elements are serialized in the order they appear in the serializer parameter list, and this is the same for functions. In other words, if you have `SERIALIZER(x, func, y)`, `func` will be run after `x` is serialized and before `y` is serialized.

## Example

```cpp
class MyClass {
    SERIALIZABLE(int, serializer::function_t, double);
  public:
    MyClass(int x, double y)
      : SERIALIZER(x_,
                   [&](serializer::Phases phase, std::string_view const&) {
                       if (phase == serializer::Phases::Serialize) {
                           std::cout << "x_ has been serialized" << std::endl;
                       } else {
                           std::cout << "x_ has been deserialize: " << x_ << std::endl;
                       }
                   }, 
                   y_)

  private:
    int x_ = 0;
    double y_ = 0;
```

## Helper macros

There are helper macros to avoid writing all the lambda. In each macro, the phase is accessible threw the `phase` parameter and the string view threw the `str` parameter.
- `SER_FUN({ /* code */ })`: generates a function that is executed during the serialization and the deserialization.
- `SER_SFUN({ /* code */ })`: generates a function that is executed during the serialization.
- `SER_DFUN({ /* code */ })`: generates a function that is executed during the deserialization.

```cpp
class MyClass {
    SERIALIZABLE(int, serializer::function_t, double);
  public:
    MyClass(int x, double y)
      : SERIALIZER(x_,
                   SER_DFUN({
                       std::cout << "x_ has been deserialize: " << x_ << std::endl;
                       std::cout << "rest of the string: " << str << std::endl;
                   }), 
                   y_)

  private:
    int x_ = 0;
    double y_ = 0;
```