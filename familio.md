### General

Basic functions are included used in the further classes:

```
def get_probability(A, B, p_type="cum"):
    /* Find the x-value in a given (cumulative) probability array B based on random value A. */
    return idx
```

```
def startstate(A):
    /* Get the startstate for the first simulation day at 4:00 AM. */
    return int(state)
```

```
def transition(A, B, T):
    /* Get the next occupancy state from current state B at time T for daytype A. */
    return int(newocc)
```

```
def duration(A, B, T):
    /* Get the duration of current state B at time T for daytype A. */
    return durat
```

Furthermore, short abbreviations-functions are defined for easier coding.

```
def rand( ):
    /* Short definition to return a random variable. */
    return random.random()
```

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


