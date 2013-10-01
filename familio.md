### Household class

A Household class is defined grouping the basic information on household composition.

```
class Household(object):
    __init__(self, name, composition, **kwargs):
        self.name = name
        self.composition = composition
        self.cluster = self.__allocate__(composition)
        // defining also:
        self.__occdict__ = {"home":1, "sleeping":2, "absent":3}
        self.__wknd__ = [#]
```

Instantiation of the Household class includes declaration of the object attributes `self.name` equal to the given name, `self.composition` equal to the given composition and `self.cluster` internally assigning the household members to certain clusters.


