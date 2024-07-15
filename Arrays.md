# Serialize arrays

## Static arrays

To serialize static arrays, we just use the standard macros and we specify the array types. **The sizes must be provided**.

```cpp
class StaticArrays {
    SERIALIZABLE(int[10], int[10][10], int[10][10][2]);

  public:
    StaticArrays(): SERIALIZER(array_, grid_, tensor_) {}

    /* ... */

  private:
    int array_[10];
    int grid_[10][10];
    int tensor_[10][10][2];
};
```

## Dynamic arrays

The dynamic pointer arrays should be wrapped in a special type `serializer::tools::DynamicArray`. This wrapper class have he following templates parameters:
- the type of the pointer (ex: `int*`)
- the types of the dimensions (ex: `size_t` or `size_t, size_t` for a 2D array)

Notice that we have to specify the types of the dimensions of the array as those ones could be stored in variable. Indeed, the size of the array may not be known at compile time or at the object's construction. In this case, we may want to store the dimensions in member variables and take them as references in the wrapper class (see: `grid_` in the example bellow). This member variables should be serialized as well and appear **before** the dynamic array in the serializer list.

```cpp
class DynamicArrays {
    SERIALIZABLE(size_t, size_t, // grid dimensions
                 serializer::tools::DynamicArray<int *, size_t>, // array_
                 serializer::tools::DynamicArray<int **, size_t&, size_t&> // grid_
    );

  public:
    explicit DynamicArrays(size_t gridWidth, size_t gridHeight)
        : SERIALIZER(
              gridWidth_, gridHeight_, // grid dimensions
              serializer::tools::DynamicArray<int *, size_t>(array_, 5), // array_
              serializer::tools::DynamicArray<int **, size_t&, size_t &>(grid_, gridWidth_, gridHeight_), // grid_
              ),
         array_(new int[5]),
         grid_(gridHeight ? new int*[gridHeight] : nullptr) {
        if (grid_) {
            for (size_t i = 0; i < gridHeight_; ++i) {
                grid_[i] = new int[gridWidth_];
            }
        }
    }

    ~WithDynamicArray() { /* delete ... */ }
    /* ... */

  private:
    int *array_ = nullptr;
    int **grid_ = nullptr;
    size_t gridWidth_ = 0;
    size_t gridHeight_ = 0;
};
```

If a grid is store in a 1 dimensional array, it is still possible to specify all the dimensions. For instance, `grid_` could have been a `int *` in the example and it would have been possible to specify the width and the height just as we did.

```cpp
// Dynamic array type for a tensor stored in a 1D pointer with a fixed last dimension
serializer::tools::DynamicArray<int *, size_t &, size_t &, size_t>
```

### Helper macro

There is a helper macro to avoid writing all the namespaces:

```cpp
SERIALIZABLE(SER_DARR_T(int *, size_t, size_t))
/* ... */
SERIALIZER(SER_DARR_T(int **, size_t, size_t)(grid_, 4, 4))
```
