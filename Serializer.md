## Main serializer class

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

Serialize a generic type registed in the type table

```cpp
template <typename T>
  requires(tools::has_type_v<T, TypeTable>)
inline constexpr void serialize_(T &&elt);
template <typename T>
  requires(tools::has_type_v<T, TypeTable>)
inline constexpr void deserialize_(T &&elt);
```

Fallback functions for non serializable types. Here either we use a custom
function if it has be implemented or we throw an exception.

```cpp
template <typename T>
  requires(concepts::NonAutomaticSerialize<T, MemT, AdditionalTypes...> &&
           !tools::has_type_v<T, TypeTable>)
inline constexpr void serialize_(T &&elt);
template <typename T>
  requires(
      concepts::NonAutomaticDeserialize<T, MemT, AdditionalTypes...> &&
      !tools::has_type_v<T, TypeTable>)
inline constexpr void deserialize_(T &&elt);
```

Serialize function for the serializable types (they have a serialize /
deserialize method).

```cpp
template <typename T>
  requires(concepts::UseSerialize<T, MemT, AdditionalTypes...> &&
           !tools::has_type_v<T, TypeTable>)
inline constexpr void serialize_(T &&elt);
template <typename T>
  requires(concepts::UseDeserialize<T, MemT, AdditionalTypes...> &&
           !tools::has_type_v<T, TypeTable>)
inline constexpr void deserialize_(T &&elt);
```

Serialize function for the trivial types.

```cpp
template <serializer::concepts::Trivial T>
  requires(!concepts::Serializable<T, MemT>)
inline constexpr void serialize_(T &&elt);
template <serializer::concepts::Trivial T>
  requires(!concepts::Deserializable<T, MemT>)
inline constexpr void deserialize_(T &&elt);
```

Serialize function for the pointer types. The pointer should be valid (nullptr
or value). On deserialization, if the pointer is not null, a dynamic allocation
is done. This memory should be handled by the user.

```cpp
template <serializer::concepts::Pointer T>
  requires(!mtf::contains_v<T, AdditionalTypes...> &&
           !tools::has_type_v<T, TypeTable>)
inline constexpr void serialize_(T &&elt);
template <serializer::concepts::ConcretePtr T>
  requires(!mtf::contains_v<T, AdditionalTypes...> &&
           !tools::has_type_v<T, TypeTable>)
inline constexpr void deserialize_(T &&elt);
```

Serialize function for smart pointers (unique and shared). The pointer should be
valid (nullptr or value).

```cpp
template <serializer::concepts::SmartPtr T>
  requires(!mtf::contains_v<T, AdditionalTypes...> &&
           !tools::has_type_v<T, TypeTable>)
inline constexpr void serialize_(T &&elt);
template <serializer::concepts::ConcreteSmartPtr T>
  requires(!mtf::contains_v<T, AdditionalTypes...> &&
           !tools::has_type_v<T, TypeTable>)
inline constexpr void deserialize_(T &&elt);
```

Serialize function for tuples (std::tuple and std::pair).

```cpp
template <serializer::concepts::TupleLike T>
inline constexpr void serialize_(T &&elt);
template <serializer::concepts::TupleLike T>
inline constexpr void deserialize_(T &&elt);
```

Serialize function for the enum types. The underlying type is used to store the
data.

```cpp
template <serializer::concepts::Enum T>
  requires(!concepts::Trivial<T>)
inline constexpr void serialize_(T &&elt);
template <serializer::concepts::Enum T>
  requires(!concepts::Trivial<T>)
inline constexpr void deserialize_(T &&elt);
```

Serialize function for strings.

```cpp
template <serializer::concepts::String T>
inline constexpr void serialize_(T &&elt);
template <serializer::concepts::String T>
inline constexpr void deserialize_(T &&str);
```

Serialize function for containers. They must be iterable.

```cpp
template <serializer::concepts::Container T>
  requires(!concepts::Trivial<T> && !concepts::Serializable<T, MemT>)
inline constexpr void serialize_(T &&elts);
template <serializer::concepts::Container T>
  requires(!concepts::Trivial<T> && !concepts::Deserializable<T, MemT>)
inline constexpr void deserialize_(T &&elts);
```

Serialize function for static arrays.

```cpp
template <serializer::concepts::StaticArray T>
inline constexpr void serialize_(T &&elt);
template <serializer::concepts::StaticArray T>
inline constexpr void deserialize_(T &&elt);
```

Serialize function for dynamic arrays (dynamic arrays should be wrap in the
DynamicArray type).

Note: memory is allocated if required. If the pointer is not set correctly, this
function may segfault. To avoid pointer management, use the containers of the
standard library instead.

```cpp
template <concepts::Pointer T, typename DT, typename... DTs>
inline constexpr void serialize_(tools::DynamicArray<T, DT, DTs...> elt);
template <concepts::Pointer T, typename DT, typename... DTs>
inline constexpr void deserialize_(tools::DynamicArray<T, DT, DTs...> elt);
```

## Helper functions

- `void append(const byte_type*, size_t count)`: append `count` bytes to the byte buffer.
- `void append<T>(T &&elt)`: append one element to the byte buffer.
- `deserializeSize<T>()`: deserialize the size of a container (return the size).
- `deserializeId()`: deserialize the identifier of a type (return the id).
- `serialize_(auto &&...)`: can be used in custom convertor for serializing multiple elements.
- `deserialize_(auto &&...)`: can be used in custom convertor for deserializing multiple elements.
