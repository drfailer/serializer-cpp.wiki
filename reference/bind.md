# Bind TODO

```cpp
/// @brief Create a function for serializing the given object using the
///        accessors.
/// @param obj       Object to serialize.
/// @param accessors Accessors to the attributes (or the attributes themselves).
/// @return Function (void(auto bytes, size_t pos = 0)) that serialize the
///         attributes accessible via `accessors`
template <typename Ser>
constexpr inline auto bindSerialize(auto &obj, auto &&...accessors)

/// @brief Create a function for deserializing the given object using the
///        accessors.
/// @param obj       Object to deserialize.
/// @param accessors Accessors to the attributes (or the attributes themselves).
/// @return Function (void(auto bytes, size_t pos = 0)) that deserialize the
///         attributes accessible via `accessors`
template <typename Ser>
constexpr inline auto bindDeserialize(auto &obj, auto &&...accessors)
```
