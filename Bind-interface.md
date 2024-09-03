## Purpose

The bind interface is another method to serialize objects outside of the class.
It is done using functions that acts similarily to `std::bind`. The functions
takes as parameters the object and the accessors to the attributes (or
references to the attributes themselves). In this case accessors means *getter*
and *setter*. Setter are recognize using this meta-function:

```cpp
template <typename R, class C, typename Arg>
struct is_setter<R (C::*)(Arg)> : std::true_type {};
```

## Functions

Creates a function for serializing the given object using the accessors. It
returns a function (void(auto bytes, size_t pos = 0)) that serialize the
attributes accessible via `accessors`

```cpp
template <typename Ser>
constexpr inline auto bindSerialize(auto &obj, auto &&...accessors)
```

Create a function for deserializing the given object using the accessors. It
returns a function (void(auto bytes, size_t pos = 0)) that deserialize the
attributes accessible via `accessors`.

```cpp
template <typename Ser>
constexpr inline auto bindDeserialize(auto &obj, auto &&...accessors)
```

## Usage

The class with standard accessors:

```cpp
class MyClass {
  public:
    /* ... */

    // standard accessors

    [[nodiscard]] int getY() { return y_; }
    [[nodiscard]] int getX() { return x_; }
    [[nodiscard]] std::string const &getStr() { return str_; }

    void setY(int y) { y_ = y; }
    void setX(int x) { x_ = x; }
    void setStr(std::string str) { str_ = std::move(str); }

  private:
    int x_;
    int y_;
    std::string str_;
};
```

Using the functions:

```cpp
MyClass original(10, 20, "Hello, World!");
MyClass other;
serializer::Bytes result;

// create a serialize function
auto serializeOrigin = serializer::bindSerialize<
    serializer::Serializer<serializer::Bytes>>(
    original, &MyClass::getX, &MyClass::getY, &MyClass::getStr);

// create a deserialize function
auto deserializeOther = serializer::bindDeserialize<
    serializer::Serializer<serializer::Bytes>>(
    other, &MyClass::setX, &MyClass::setY, &MyClass::setStr);

// serialize origin into result
serializeOrigin(result);

// deserialize other from result
deserializeOther(result);
```
