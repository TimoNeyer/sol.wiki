# References

Allow low level access and ADTs

## `&` Operator

You can get the reference of a variable, use `&`:

```sol
let x: u8 = 69;
const addr: *u8 = &x;
```

## `*` Operator

To dereference a reference, use the `*` Operator:

```sol
assert(x == *addr);
```

## Precedence

The Reference Operators always have the highest precedence.
