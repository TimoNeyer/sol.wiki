# Optionals

Like in other programming languages, the use of optionals shall increase safety.

## Unwrapping

To assert a variable has indeed value, we can use the following:

### if statement

```text
let x: ?u8 = 0;
if (x) |value| {
  // do something
} else |_| {
  // do something
}
```

important to note is the empty capture in the else block. This is currently
necessary due to it being a Union.

### forced unwrapping

```text
let x: ?u8 = 0;
let y: u8 = x.?;
```

note that this would panic if x was indeed null.

### inline with alternative

```text
let x: ?u8 = 0;
let y: u8 = x else 1; 
```

This would assign the value to y if x was null.