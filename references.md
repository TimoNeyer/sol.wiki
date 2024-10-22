# References

Allow low level access and ADTs

## new

sol uses the `new [type]` keyword to get a heap allocated reference to the given type.

## Garbage collection

When switching the state, a left behind references is deallocated recursively,
so that if a reference references another reference (e.g. linked list), the 
tail of ths will also be freed.
