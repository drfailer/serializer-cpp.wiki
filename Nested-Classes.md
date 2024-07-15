# Serialize nested classes

For nested classes, it works exactly the same way as for the [simple classes](Simple-Class). However, the nested class must implement a **copy constructor** and an **copy assignment operator**.

```cpp
#include "serializer/serializer.hpp"
#include "simple.hpp"

class Composed {
    SERIALIZABLE(Simple, int, double);
  public:
    Composed(const Simple &s = Simple(0, 0), int z = 0, double w = 0.0)
        : SERIALIZER(s_, z_, w_), s_(s), z_(z), w_(w) {}
    /* ... */

  private:
    Simple s_;
    int z_;
    double w_;
};
```