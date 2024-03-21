# Using a convertor

The convertor is a class in which we have the macro `CONVERTOR` at the end. This class will contain all the additional `serialize` or `deserialize` functions we need to handle types that are not supported by the library.

To define conversion function, we use two macros:

- `serialize_custom_type(const MyType &elt)` ().
- `deserialize_custom_type(MyType, const std::string& str)`

Here, `MyType` is the type we want to add the support for and `str` is the string the deserialization function takes as input.

To use this convertor, we have to replace the `SERIALIZABLE` macro with `SERIALIZABLE_WITH_CONVERTOR` in the classes. This new macro works similarly to the first one but it takes the type of the convertor as first argument.

## Example

### Convertor

In this example, we will add the support for `QString` from the `Qt` framework. This type will be treated like strings. The `serialize` function will put the content of the string between `"` and the `deserialize` function will get the value back by removing the double quotes.

```cpp
#include "serializer/convertor.hpp"

struct QtConvertor {
    deserialize_custom_type(QString, const std::string& str) {
        return QString::fromUtf8(str.substr(1, str.size() - 2).c_str());
    }

    serialize_custom_type(const QString &elt) {
        std::ostringstream oss;
        oss << "\"" << elt.toStdString() << "\"";
        return oss.str();
    }

    CONVERTOR;
};
```

### The class

Now we can use our convertor in the serialized class:

```cpp
class QtClass {
    SERIALIZABLE_WITH_CONVERTOR(QtConvertor, QString);
  public:
    QtClass() : SERIALIZER(str) {}
    /* ... */

  private:
    QString str;
}
```

## With inheritance

We can use `SERIALIZABLE_CUSTOM(Convertor, Super, ...)` if we want to specify a super class.