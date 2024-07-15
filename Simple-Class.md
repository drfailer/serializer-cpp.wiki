# Serialize a simple class

To generate code, the target class must use the `SERIALIZABLE` macro. This is a
variadic macro function that takes the types of the attributes that will be
serialized. Then we use the `SERIALIZER` macro function that takes references to the
attributes to serialize as argument. Be careful not to pass references to the attributes
of the constructor (the name must differ). After this two things have been done, we can use,
`serialize` and `deserialize` methods on the objects.

```cpp
#include "serializer/serializer.hpp"

class Simple {
    SERIALIZABLE(int, double); // this class can be serialized
  public:
    // we have to call the SERIALIZER in the constructor parameters list
    Simple(int x = 0, double y = 0) : SERIALIZER(x_, y_), x_(x), y_(y) {}
    Simple(const Simple &other) : Simple(other.x_, other.y_) {} // we must init the serializer list so we call the other constructor

    /* ... */

  private:
    int x_;
    double y_;
};
```

The `SERIALIZE` macro adds this functions to the class:

- `std::string serialize()`: serializes the object and returns the result as a string.
- `void deserialize(std:string)`: deserializes the object using the given string.
- `void serializeFile(std::string)`: serializes the object and puts the result into the given file.
- `void deserializeFile(std:string)`: deserializes the object using the content of the given file.

## Usage

```cpp
void main(int argc, char** argv) {
    Simple s1(1, 2);
    Simple s2;
    std::string result;

    result = s.serialize();
    s2.deserialize(result);

    assert(s1 == s2)

    // with files
    s.serializeFile("./simple.txt");
    s2.deserializeFile("./simple.txt");

    assert(s1 == s2)
```

## Warning

Everything after the `SERIALIZABLE` macro is private. The public visibility must be specified even when the `struct` keyword is used to define objects.