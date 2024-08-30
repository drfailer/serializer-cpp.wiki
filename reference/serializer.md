# Serializer TODO

This is the class that contains the serialization functions for the default
supported types.

## The class

Types:

- `type_table`: type table.
- `id_type`: type of the identifiers in the type table.
- `mem_type`: type of the byte buffer.
- `byte_type`: type of the bytes

Attributes:

- `mem`: reference to the buffer of bytes.
- `pos`: position in the buffer.

Constructor:

```cpp
constexpr Serializer(MemT &mem, size_t pos = 0) : mem(mem), pos(pos) {}
```

## `serialize_` and `deserialize_`

This there is one pair of these functions per type.

TODO

## Helper functions

- `void append(const byte_type*, size_t count)`
- `void append<T>(T &&elt)`
