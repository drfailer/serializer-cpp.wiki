# Serializing pointers

The library can managed pointers directly, however, pointers must be **valid**.
This means that when the `serialize` or `deserialize` function is called, the
pointer is either `nullptr` or it points to a valid memory.

During deserialization, if the pointer is `nullptr`, the memory is reallocated.
Otherwise, the pointed value is changed. This means that after deserialization,
memory must be deleted.

The **shared_ptr** and **unique_ptr** are also serializable.

```cpp
class Pointers {
  public:
    /* ... */
    SERIALIZE(ptr, shared_, unique_);

  private:
    int *ptr_ = nullptr;
    std::shared_ptr<int> shared_ = nullptr;
    std::unique_ptr<int> unique_ = nullptr;
};
```

**Warn**: no verification is made for recursive pointers. This case has to be handled manually, an example is shown in the [reference](https://github.com/drfailer/serializer-cpp/wiki/Serializer-functions)
