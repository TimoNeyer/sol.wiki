# Operators in Sol

## Incrementing/decrementing

The `++` Operator works as in other languages like C, where when placed before
the variable name it gets incremented before usage and if placed afterwards the
variable gets incremented after usage. The same applies for `--`.

```text
x: int = 0;
print(x); // 0
print(x++) // 0
print(x); // 1
print(++x) // 2
```

## Catching

Catching variables in conditionals is possible by capturing it in `|name|`:

```text
if (function()) |value| {
  print(value);
} else |err| {
  eprint(err);
}
```

The same is possible in loops:

```text
while (function()) |value| {
  print(value);
} else |err| {
  eprint(err);
}
```

```text
for (array) |value| {
  print(value)
}

for (0..128) |i| {
  print(i);
}
```

This also applies for applied ranges in switch statements:

```text
let x: u8;
switch(x) {
  case (20..128) |char: chr| {
    print(char);
  }
  case (_) |value| {
    print("this is not an ascii character: ", value);
  }
}
```

## ? debug tooling

If a statement is prepended with a `?` it will be ignored in compilation without
debugging.

```text
let x: int = myfunction();
?print(x);
```
