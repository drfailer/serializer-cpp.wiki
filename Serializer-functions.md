## Purpose

This feature can be used to un code during the serialization / deserialization,
either for debugging or for serialiazing elements.

## Principle

To use this feature, we must give a special function to the serialize functions
(or the macros).

**Note**: The elements are serialized one by one following the order of the
parameters for the function / macro. This means that if the member `x` is the
first argument and the function `foo` the second, `foo` will be executed after
`x` is serialized.

```cpp
SERIALIZE(foo, [&]<serializer::tools::Phases Phase, typename Ser>(
                [[maybe_unused]] serializer::tools::Context<Phase, Ser> &&context) {
                if constexpr (Phase == serializer::tools::Phases::Serialization) {
                  // executed duing serialization
                } else {
                  // executed during deserialization
                }
            })
```

The function must be a template lambda that takes two template parameters: the
phase and the type of the serializer. The phase is an enum that is used to know
if the function is executed during serialization or deserialization. It is a
template argument so we can use an `if constexpr` in the function. This is
important for the condition to be evaluated at compile time because we might
want to modify the object during the deserialization, but the serialize function
is `const`. The other solution is not to use the macro.

The `context` argument gives access to the serializer object.

```cpp
context.serializer.serialize_(...);
context.serializer.deserialize_(...);
```

## Helper macros

There are 3 helper macros that can be used to write the function:

- `SER_FUN(code)`: creates a lambda that is executed during the serialization
  and the deserialization.
- `SER_SFUN(code)`: creates a lambda that is executed during the serialization.
- `SER_DFUN(code)`: creates a lambda that is executed during the deserialization.

## Example

Serialize a binary tree node. The function is used to set the value of the
`father` pointer as this member cannot be serialzed directly (recursive
pointer).

```cpp
template <typename T> struct Node {
  public:
    /* ... */
    SERIALIZE(value, left, right, SER_DFUN({
                  if (this->left)
                      this->left->father = this;
                  if (this->right)
                      this->right->father = this;
              }));

    T value;
    Node<T> *father = nullptr;
    Node<T> *left = nullptr;
    Node<T> *right = nullptr;
};
```
