# Wiki: serializer-cpp

`serializer-cpp` is a C++20 library that provides macros and very generic code to make any class serializable by writing as little code as possible. The serialization is done in binary as it is fast and it takes a small space.

## Use cases

- [Serialize a simple class](Simple-Class)
- [Serialize a nested class](Nested-Classes)
- [Inheritance](Inheritance)
- [Add support for external types](External-Types)
- [Polymorphic objects](Polymorphism)
- [Serialize arrays](Arrays)
- [Running function during the serialization](Functions)


## Avoid these mistakes

- The `SERIALIZABLE` macro **must** be private: this macro has to change the visibility of the elements that are added to the class (functions and the `__serializer__` attribute), so everything after is set to private.
- The members are serialized in the same order they appear in the `SERIALIZER` macro. You have to be careful when use use serializer functions or when you deserialize dynamic arrays (if the size is know only during the deserialization, the corresponding members must appear before the array in the list).
- If you change a class by adding a new attribute, you won't be able to deserialize an old file (the format that has been chosen lite and can be parsed really quickly, but it comes with some limitations).
- All the pointers have to be properly initialized, either with `nullptr` or with memory.
- Deserialized pointers are dynamically allocated and they must be deleted.
- Use functions or custom convertor to serialize cyclic data structures properly, otherwise, the serializer will be locked in an infinite loop. In this case, you will have to handle your pointers by hand.