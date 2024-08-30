# Serialize external types

It is possible to add support for external types using a custom convertor. As
mentionned in the tutorial on [polymorphism](polymorphism.md), the type
`serializer::Serializer` as the following template parameters:

- `MemT`: the type of the bytes buffer.
- `TypeTable`: the type table.
- `...AdditionalTypes`: additional types!

To add support for external types, we use the last parameter. Here is the
declaration of the serializer type:

```cpp
template <typename MemT, typename TypeTable = tools::TypeTable<>,
          typename... AdditionalTypes>
struct Serializer : Serialize<AdditionalTypes>...;
```

The serializer inherits from multiple `Serialize` types. The `Serialize` type
has two virtual pures functions that should be overriden in a custom convetor:

```cpp
template <typename T>
struct Serialize {
    constexpr virtual void serialize(T const &) = 0;
    constexpr virtual void deserialize(T &) = 0;
};
```

## Example

Let's consider an `Unknown` type that has one attribute `x` accessible with
`getX` and `setX`.

```cpp
struct Unknown {
  int getX();
  void setX(int);
}
```

We can create an custom serializer to handle external types by inheriting from
the default serializer (we have to specify the additional types):

```cpp
template <typename MemT>
struct UnknownSerializer
    : serializer::Serializer<MemT, serializer::tools::TypeTable<>, Unknown> {
    // Use the constructor of the serializer
    using serializer::Serializer<MemT, serializer::tools::TypeTable<>,
                                 Unknown>::Serializer;
    // byte type alias (std::byte if using serializer::Bytes)
    using byte_type =
        serializer::Serializer<MemT, serializer::tools::TypeTable<>,
                               Unknown>::byte_type;

    constexpr void serialize(const Unknown &u) override {
        this->serialize_(u.x());
    }

    constexpr void deserialize(Unknown &elt) override {
        int x;
        this->deserialize_(x);
        elt.setX(x);
    }
};
```

In the custom serializer, the functions for serializing and deserializing
additional types are overridden. In this functions, it is possible to use the
default methods of the serializer:

- `serialize_(auto)`: serialize a element that is supported by default.
- `deserialize_(auto)`: deserialize a element that is supported by default.
- `append(const byte_type*, size_t)`: append some bytes to the memory.
- more explained in the [reference](../reference/reference.md).
