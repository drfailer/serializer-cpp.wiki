# Super

`Super` is a wrapper type that is used to call the `serialize` and `deserialize`
functions of the super types. To use this wrapper type in the macros (or in the
functions directly), we can use the function
`serializer::tools::super<SuperType>(SubType *)`.

```cpp
SERIALIZE(serializer::tools::super<SuperClass>(this), m_);
```
