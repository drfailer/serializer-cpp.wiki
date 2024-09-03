## `serialize` and `deserialize` functions

These functions are can be used outside de the macros. Each function takes the byte buffer `mem` and the position `pos` as parameter.

## `serialize` and `deserialize`

Serialize the arguments into the memory buffer at the given position.

Template parameter: `Ser` which is the type of the serializer.

Parameters:

- `mem`:  Buffer for storing the serialized data.
- `pos`:  Start position in the buffer for serializing / deserializing the data.
- `args`: Values to serialize / deserialize.

Output: Position of the next element in the buffer.

```cpp
template <typename Ser>
inline constexpr size_t serialize(auto &mem, size_t pos, auto &&...args)

template <typename Ser>
inline constexpr size_t deserialize(auto const &mem, size_t pos, auto &&...args)
```

## `serializeWithId` and `deserializeWithId`

Serialize the members and the id if required (if the type is not present in the
type table, the id is not serialized).

Template parameters:

- `Ser`: Serializer type.
- `T`: Type serialize (used for the id).

Parameters:

- `mem`:  Buffer for storing the serialized data.
- `pos`:  Start position in the buffer for serializing / deserializing the data.
- `args`: Values to serialize / deserialize.

Output: Position of the next element in the buffer.

```cpp
template <typename Ser, typename T>
constexpr inline size_t serializeWithId(auto &mem, size_t pos, auto &&...args)

template <typename Ser, typename T>
constexpr inline size_t deserializeWithId(auto const &mem, size_t pos, auto &&...args)
```

## `serializeStruct` and `deserializeStruct`

Serialize obj into mem at pos using a `bit_cast`.

Template parameter: `T` which is the Object type (this).

Parameters

- `mem`:  Buffer for storing the serialized data.
- `pos`:  Start position in the buffer for serializing / deserializing the data.
- `obj`: Pointer to the object that is serialized.

Output: Position of the next element in the buffer.

```cpp
template <typename T>
    requires(std::is_trivially_copyable_v<T> &&
             std::is_trivially_copy_assignable_v<T>)
inline constexpr size_t serializeStruct(auto &mem, size_t pos, T const *obj)

template <typename T>
inline constexpr size_t deserializeStruct(auto const &mem, size_t pos, T *obj)
```
