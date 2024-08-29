# Serialize a class

To be serializable, the class must contain the `SERIALIZE` macro, that takes as
arguments the members that are serialized. In the `Point` class bellow, `x_` and
`y_` are serialized.

```cpp
#include <serializer/serializer.hpp>
#include <serializer/tools/macros.hpp>

class Point {
  public:
    /* ... */

    SERIALIZE(x_, y_);

  private:
    int x_;
    int y_;
};
```

## Usage

The macro generate a `serialize` and `deserialize` member functions in the
class.

```cpp
void main(int argc, char** argv) {
    Point s1{1, 2};
    Point s2;
    serializer::Bytes result;

    // serialize
    s.serialize(result);

    // deserialize
    s2.deserialize(result);

    assert(s1 == s2)
```

The generated functions take two arguments:

- `mem`: bytes buffer (`serializer::Bytes`, `std::vector<char>`, ...).
- `pos` (default = 0): position in the buffer of bytes.

## Nested classes

In the example bellow, the `SERIALIZE` macro is used with a vector of `Point`.
Since `Point` is serializable it will work.

```cpp
class Points {
  public:
    /* ... */

    SERIALIZE(points_);

  private:
    std::vector<Point> points_;
}
```

## Goin further

- [Inheritance and polymorphism](inheritance.md)
- [Serialization without macros](no-macros.md)
- [Trivial types](trivial-types.md)
