# Using a convertor

The convertor is a class that inherits from `serializer::Convertor`. In the convertor, we have to specify all the new supported types in the template parameters of the default convertor. For instance, if we want to add the support for the types `External1` and `External2`, here is what we would write:

```cpp
struct MyConvertor : serializer::Convertor<External1, External2> {
    // External 1
    std::string &serialize(External1 const &, std::string &str) const override { ... }
    External1 deserialize(std::string_view &str, External1 &) override { ... }
    // External 2
    std::string &serialize(External2 const &, std::string &str) const override { ... }
    External2 deserialize(std::string_view &str, External2 &) override { ... }
};
```

For each type, we have to override the corresponding `serialize` and `deserialize` functions (these are pure virtual by default). In these functions, we can call the `serialize_` and `deserialize_` functions of the default convertor (notice the `_` at the end) if we need to.

## Example

### Convertor

In this example, we will add the support for `QString` from the `Qt` framework.

```cpp
#include <serializer/serializable.hpp>
#include <QString>

struct QtConvertor : serializer::Convertor<QString> {
    std::string &serialize(QString const &qstr, std::string &str) const override {
        return serialize_(qstr.toStdString(), str);
    }

    QString deserialize(std::string_view &str, QString &qstr) override {
        std::string result;
        result = deserialize_(str, result);
        return qstr;
    }
};
```

In this example, we use the functions of the default convertor. If we don't want to, we have to modify str, either by using the `append` method to add data (we can use `reinterpret_cast<char *>(&elt)` to convert the element) or by using `substr` on the `string_view` to remove the parsed data.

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