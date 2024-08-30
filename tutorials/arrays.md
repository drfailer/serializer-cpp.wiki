# Serializing dynamic arrays

To serialize dynamic arrays, the library uses a wrapper type:
`serializer::tools::DynamicArray`. The constructor of the dynamic arrays takes
as parameter the reference to the pointer that should be serialized, and the
size of the array.

During the deserialization, if the pointer is set to `nullptr`, the memory is
**allocated**. Otherwise, the memory is **not reallocated** (meaning that the
pointer should be **valid** and **allocated with the right size**). Be carefull
to delete the memory after the deserialization.

Here are a few examples of dynamic array creation.

```cpp
// the pointers

int *ptr1;   // 1d pointer
int **ptr2;  // 2d pointer
int ***ptr3; // nd pointer
int *ptr12;  // 2d array stored in a 1d pointers

// the sizes (size_t here, but can be int, ...)

size_t size1;     // ptr1[size1]
size_t size2Dim1; // ptr2[size2Dim1][10]
// ptr3[size3Dim1][10][size3Dim3]
size_t size3Dim1;
size_t size3Dim3;
// ptr12[size12]
size_t size12;


// serialize

SERIALIZE(
    // serialize the sizes at the beginning !
    serializer::tools::DynamicArray(ptr1, size1),
    serializer::tools::DynamicArray(ptr2, size2Dim1, 10),
    serializer::tools::DynamicArray(ptr3, size3Dim1, 10, size3Dim3),
    serializer::tools::DynamicArray(ptr12, size12),
);
```

The dynamic array can wrap any pointer of any dimension, and the size can be
known at compile time or at runtime.

**Warn**: the size of the array must be deserialized before the array itself, so
the members should be at the beginning of the list.

**Note**: The macro `SER_DARR` can be used to avoid writting
`serializer::tools::DynamicArray` by hand.

```cpp
SERIALIZE(
    // serialize the sizes at the beginning !
    SER_DARR(ptr1, size1),
    SER_DARR(ptr2, size2Dim1, 10),
    SER_DARR(ptr3, size3Dim1, 10, size3Dim3),
    SER_DARR(ptr12, size12),
);
```
