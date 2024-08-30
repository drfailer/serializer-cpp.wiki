# Serialization without macros

The library has been designed with macros in mind. However, the generated code
is very simple and it is absolutely possible to write it by hand.

## `SERIALIZE`

The most basic `serialize` and `deserialize` functions are these ones:

```cpp
constexpr size_t serialize(auto &mem, size_t pos = 0) const {
    return serializer::serialize<
        serializer::Serializer<decltype(mem)>>(mem, pos, members...);
}

constexpr size_t deserialize(auto &mem, size_t pos = 0) {
    return serializer::deserialize<
        serializer::Serializer<decltype(mem)>>(mem, pos, members...);
}
```

Here we use `serializer::serialize<Serializer>(mem, pos, members...)` (and the
corresponding `deserialize` function) that takes as parameter the buffer of
bytes, the position and the members. The template parameter is the buffer of
bytes.

The `SERIALIZE` macros uses the function
`serializer::serializeWithId<Serializer, Type>(mem, pos, members...)`. This
function adds the identifier of the type automatically if it is present in the
type table of the serializer (see [inheritence and
polymorphism](inheritance.md)).

## `SERIALIZE_CUSTOM`

The generated functions are the same as above, but a custom serializer is used
instead of the default one `serializer::Serializer`. Here is an example using
the identifiers.

```cpp
using MySerializer = serializer::Serializer<serializer::Bytes, MyTypeTable>;

constexpr size_t serialize(auto &mem, size_t pos = 0) const {
    return serializer::serializeWithId<MySerializer, decltype(this)>(
        mem, pos, members...);
}

constexpr size_t deserialize(auto &mem, size_t pos = 0) {
    return serializer::deserializeWithId<MySerializer, decltype(this)>(
        mem, pos, members...);
}
```

## `VIRTUAL_SERIALIZE` and `SERIALIZE_OVERRIDE`

This two macros generates a similar code as above with the `virtual` and
`override` keywords. The only difference here is that we cannot use `auto` for
the buffer type.
