# Identifiers

By default, identifiers are used to handle polymorphism, however, they can be
used in other ways.

## The type table

The type table is just a struct that contains a list of types. It has two
members:

- `id_type`: type of the identifier (number like `unsigned int` or `size_t`).
- `size`: number of types.

## `has_type_v`

This meta-function can be used to know if a type is in the type table.

```cpp
using TutoTable = serializer::tools::TypeTable<SuperClass, SubClass>;

serializer::tools::has_type_v<SuperClass, TutoTable>; // true
serializer::tools::has_type_v<int, TutoTable>; // false
serializer::tools::has_type_v<const SubClass, TutoTable>; // true
serializer::tools::has_type_v<SubClass*, TutoTable>; // true
serializer::tools::has_type_v<std::shared_ptr<SubClass>, TutoTable>; // true
serializer::tools::has_type_v<std::unique_ptr<SubClass>, TutoTable>; // true
```

## `hasId`

This function can be used to know if the type corresponding to the given id is
present in the type table.

```cpp
hasId(0, TutoTable()); // true
hasId(1, TutoTable()); // true
hasId(10, TutoTable()); // false
```

## `getId`

The function `serializer::tools::getId<Target>(typeTable)` can be used to get
the identifier of the type `Target` in the `TypeTable`. There is an overload to
this function to get the identifier from the byte buffer (the identifier must be
at the **beginning of the buffer**).

```cpp
serializer::tools::getId<SubClass>(TutoTable());
serializer::tools::getId<TutoTable>(bytes, pos);
```

## `applyId`

The function `serializer::tools::applyId(id, typeTable, function)` can be used
to execute a function on the type with the identifier `id` in the given type
table. The given function must implement a template `operator()`.

```cpp
auto id = serializer::tools::getId<TutoTable>(bytes, pos);
serializer::tools::applyId(id, TutoTable(), [&]<typename T>() {
  T myType.
  pos = myType.deserialize(mem, pos);
  process(myType);
})
```

**Warn**: be careful with the position in the buffer when there are multiple
objects.

## `createId`

This function create a type contained in the type table. It is used in the
serializer to create polymorphic types. It works as follows:

- If the id is not in the type table, the function throws `IdNotFoundError`.
- If the element is not generic, the function creates the element directly.
- Otherwise, it iterates on the types in the type table to found the right type.

Note that the created element can be a pointer, a `shared_ptr`, a `unique_ptr`
or a normal value.

```cpp
auto id = serializer::tools::deserializeId(elt);
serializer::tools::createId<TypeTable>(id, elt);
```

## Managing identifiers for non polymorphic

It is recommended to managed identifiers for non polymorphic types manually
because the deserialization of the object will be faster. The only rule is that
the identifier should always be the first element serialized.

```cpp
SERIALIZE(serializer::tools::getId<ThisType>(TypeTable<T>()), members...);
```

