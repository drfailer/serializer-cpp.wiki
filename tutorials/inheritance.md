# Inheritance and polymorphism

## `super`

To make sure that the serialize functions of the super class are called, we use
the function `serializer::tools::super<SuperType>(SubType *)`. This function
create a wrapper object that will call the methods of the super class during the
serialization.

```cpp
class SubClass : public SuperClass {
  public:
    /* ... */
    SERIALIZE(serializer::tools::super<SuperClass>(this), m_);

  private:
    int m_;
};
```

It is possible to serialize classes using the `SERIALIZE` macro as it is done
above. However, in this case, polymorphism will not be handled automatically and
the elements that are serialized must be of the desired type.

## Handle polymorphism

Polymorphic types have to be registered in a type table that will be used to
define an identifier to the type. The identifier can then be handled manually or
automatically using a custom serializer.

### The type table

The type table is a type defined using the struct `TypeTable` that takes as
template parameter all the registered types. In this example, two types will be
serialized: `SuperClass` and `SubClass`.

```cpp
using TutoTable = serializer::tools::TypeTable<SuperClass, SubClass>;
```

### `VIRTUAL_SERIALIZE` and `SERIALIZE_OVERRIDE`

To handle polymorphism, the generated functions have to be virtual, and the
methods of the sub-class have to override those in the super class. These two
macros are used the same way: The first argument is the serializer type (which
will be described later), and the rest of the arguments are the elements to
serialize.

```cpp
VIRTUAL_SERIALIZE(Serializer, Types...);
SERIALIZE_OVERRIDE(Serializer, Types...);
```

### Custom serializer

The default serializer type is `serializer::Serializer`. It is a template
structure that takes 3 arguments:

- `MemT`: the type of the bytes buffer.
- `TypeTable`: the type table.
- `...AdditionalTypes`: additional types (not used here).

In this case, we want to create a custom convertor by specifying the type of the
buffer and the type table. The easiest way is to create a type alias.

```cpp
using TutoSerializer = serializer::Serializer<serializer::Bytes, TutoTable>

class SuperClass {
  public:
    /* ... */
    VIRTUAL_SERIALIZE(TutoSerializer, m_);

  private:
    int m_;
};

class SubClass {
  public:
    /* ... */
    SERIALIZE_OVERRIDE(TutoSerializer, serializer::tools::super<Mother>(this),
                       m_);

  private:
    int m_;
};
```

In the classes that use the `SuperClass`, we can use the macro
`SERIALIZE_CUSTOM` to use the custom serializer.

```cpp
class SuperCollection {
  public:
    /* ... */

    SERIALIZE_CUSTOM(TutoSerializer, elements)

  private:
    std::vector<SuperClass*> elements;
};
```

With `SERIALIZE_CUSTOM`, the type of the bytes buffer in the `serialize` and
`deserialize` functions is generic. The macro `SER_MEMT` can be used to access
this type

```cpp
template <typename MemT>
using TutoSerializer = serializer::Serializer<MemT, TutoTable>
/* ... */
SERIALIZE_CUSTOM(TutoSerializer<SER_MEMT>, elements)
```

## Goin further

- [adding support for external type usin custom serializer](external-types.md)
- [using identifiers](identifiers.md)
- [Serialization without macros](no-macros.md)
