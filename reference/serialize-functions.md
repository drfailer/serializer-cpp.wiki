# Serialize and deserialize functions TODO

## `serialize` and `deserialize`

```cpp
/// @brief Serialize the arguments into the memory buffer at the given position.
/// @tparam Ser Serializer type.
/// @param mem  Buffer in which the serialized data will be stored.
/// @param pos  Start position in the buffer for serializing the data.
/// @param args Values to serialize
/// @return Position of the next element in the buffer.
template <typename Ser>
inline constexpr size_t serialize(auto &mem, size_t pos, auto &&...args)

/// @brief Deserialize the arguments from the memory buffer at the given
///        position.
/// @tparam Ser Serializer type.
/// @param mem  Buffer in which the serialized data is be stored.
/// @param pos  Start position in the buffer for deserializing the data.
/// @param args references to the variables that are deserialized.
/// @return Position of the next element in the buffer.
template <typename Ser>
inline constexpr size_t deserialize(auto const &mem, size_t pos, auto &&...args)
```

## `serializeWithId` and `deserializeWithId`

```cpp
/// @brief Serialize the members and the id if required (if the type is not
///        present in the type table, the id is not serialized).
/// @tparam Ser Serializer type.
/// @tparam T Type serialize (used for the id).
/// @param mem Buffer of bytes that will contain the serialized data.
/// @param pos Position in mem.
/// @param args Elements that are serialized.
template <typename Ser, typename T>
constexpr inline size_t serializeWithId(auto &mem, size_t pos, auto &&...args)

/// @brief Deserialize the members and the id if required (if the type is not
///        present in the type table, the id is not serialized).
/// @tparam Ser Serializer type.
/// @tparam T Type serialize (used for the id).
/// @param mem Buffer of bytes that contains the serialized data.
/// @param pos Position in mem.
/// @param args Elements that are deserialized.
template <typename Ser, typename T>
constexpr inline size_t deserializeWithId(auto const &mem, size_t pos, auto &&...args)
```

## `serializeStruct` and `deserializeStruct`

```cpp
/// @brief Serialize obj into mem at pos using a bit_cast.
/// @tparam T Object type (this).
/// @param mem Buffer in which the serialized data is be stored.
/// @param pos Start position in the buffer for serializing the data.
/// @param obj Pointer to the object that is serialized.
/// @return Position of the next element in the buffer.
template <typename T>
    requires(std::is_trivially_copyable_v<T> &&
             std::is_trivially_copy_assignable_v<T>)
inline constexpr size_t serializeStruct(auto &mem, size_t pos, T const *obj)

/// @brief Deserialize obj from mem at pos using a bit_cast.
/// @tparam T Object type (this).
/// @param mem Buffer in which the serialized data is be stored.
/// @param pos Start position in the buffer for deserializing the data.
/// @param obj Pointer to the object that is deserialized.
/// @return Position of the next element in the buffer.
template <typename T>
inline constexpr size_t deserializeStruct(auto const &mem, size_t pos, T *obj)
```
