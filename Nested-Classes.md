# Serialize nested classes

For nested classes, it works exactly the same way as for the [simple classes](Simple-Class). However, the nested class must implement a **copy constructor** and an **copy assignment operator**.

```cpp
#include "serializer/serializer.hpp"
#include "simple.hpp"

class Composed {
    SERIALIZABLE(Simple, int, double);
  public:
    Composed(const Simple &_s = Simple(0, 0), int _z = 0, double _w = 0.0)
        : SERIALIZER(s, z, w), s(_s), z(_z), w(_w) {}
    /* ... */

  private:
    Simple s;
    int z;
    double w;
};
```