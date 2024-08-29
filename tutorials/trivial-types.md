# Trivial types

Struts that are trivially copyable and trivially constructible can be serialized
automatically. This types are directly converted into binary during the
serialization (**be careful with pointers**). This is interesting as it is very
fast, especially if the type is stored in contiguous containers (the pointer is
directly given to `memcpy`).

```cpp
struct Point {
    int x;
    int y;
};


class Points {
  public:
    /* ... */
    SERIALIZE(points_); // very fast serialization

  private:
    std::vector<Point> points_;
}
```

**Note**: if the `SERIALIZE` macro is used in the type definition, the
serialized method will always be used. The macro can be used when the type has
pointers or when all the elements should not be serialized.
