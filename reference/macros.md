# Serialize Macros

The serialize macros are used **in the classes** to generate the code for
`serialize` and `deserialize` functions in the classes.

__TOC__

## `SERIALIZE`

Generate the serialize functions using the default serializer.

### Usage

```cpp
SERIALIZE(x_, y_, z_);
```

### Generated code

Here `serializeWithId` doesn't serialize the identifier of the type since the
default type table is empty.

```cpp
constexpr size_t serialize(auto &mem, size_t pos = 0) const {
    return serializer::serializeWithId<
        serializer::Serializer<decltype(mem)>, decltype(this)>(mem, pos, x_, y_, z_);
}
constexpr size_t deserialize(auto &mem, size_t pos = 0) {
    return serializer::deserializeWithId<
        serializer::Serializer<decltype(mem)>, decltype(this)>(mem, pos, x_, y_, z_);
};
```

## `SERIALIZE_CUSTOM`

Used to generate the serialize functions with a custom serializer.

### Usage

```cpp
template <typename MemT>
using Ser = serializer::Serializer<MemT, TypeTable>;
SERIALIZE_CUSTOM(Ser<SER_MEMT>, members...);
```

### Generated Code

```cpp
constexpr size_t serialize(auto &mem, size_t pos = 0) const {
    return serializer::serializeWithId<
        Ser<decltype(mem)>, decltype(this)>(mem, pos, members...);
}
constexpr size_t deserialize(auto &mem, size_t pos = 0) {
    return serializer::deserializeWithId<
        Ser<decltype(mem)>, decltype(this)>(mem, pos, members...);
};
```

## `VIRTUAL_SERIALIZE`

### Usage

```cpp
VIRTUAL_SERIALIZE(Serializer, members...)
```

### Generated Code

```cpp
constexpr virtual size_t serialize(typename Serializer::mem_type &mem,
                                   size_t pos = 0) const {
    return serializer::serializeWithId<
        Serializer, decltype(this)>(mem, pos, members...);
}
constexpr virtual size_t deserialize(typename Serializer::mem_type &mem,
                                     size_t pos = 0) {
    return serializer::deserializeWithId<
        Serializer, decltype(this)>(mem, pos, members...);
}
```

## `SERIALIZE_OVERRIDE`

### Usage

```cpp
SERIALIZE_OVERRIDE(Serializer, members...)
```

### Generated Code

```cpp
constexpr size_t serialize(typename Serializer::mem_type &mem,
                                   size_t pos = 0) const override {
    return serializer::serializeWithId<
        Serializer, decltype(this)>(mem, pos, members...);
}
constexpr size_t deserialize(typename Serializer::mem_type &mem,
                                     size_t pos = 0) override {
    return serializer::deserializeWithId<
        Serializer, decltype(this)>(mem, pos, members...);
}
```

## `SERIALIZE_EMPTY`

Should be used when a class should be serializable but nothing should be
serialized. For instance, when a super-class should be serializable and
not abstract.

### Usage

```cpp
SERIALIZE_EMPTY(Serializer);
```

### Generated Code

```cpp
constexpr virtual size_t serialize(typename Serializer::mem_type &, size_t = 0) const {
    return 0;
}
constexpr virtual size_t deserialize(typename Serializer::mem_type &, size_t = 0) {
    return 0;
};
```

## `SERIALIZE_ABSTRACT`

### Usage

```cpp
SERIALIZE_ABSTRACT(Serializer);
```

### Generated Code

```cpp
virtual size_t serialize(typename Serializer::mem_type &, size_t = 0) const = 0;
virtual size_t deserialize(typename Serializer::mem_type &, size_t = 0) = 0;
```

## `SERIALIZE_STRUCT`

Used for optimization. The object will be serialized / deserialized using a
`bit_cast`. If the element is store in a contiguous container, the elements will
be serialized one by one.

### Usage

```cpp
SERIALIZE_STRUCT();
```

### Generated Code

```cpp
constexpr size_t serialize(auto& mem, size_t pos = 0) const {
    return serializer::serializeStruct(mem, pos, this);
}
constexpr size_t deserialize(auto const& mem, size_t pos = 0) {
    return serializer::deserializeStruct(mem, pos, this);
};
```
