# Derivation

a driving factor in sol

## concept

A state may get all variables and functions from another state to expand that
state. The name of the state providing the attributes is called Composer and
the state receiving the attributes is called Derivation. The concept is
basically inheritance found in OOP.

## definition

Making a state derive the attributes and functions of another state you may
use a colon:

```sol
state First {
  int counter;
  entry {
    // content
  }
}

state Second : First {
  entry {
    // content
  }
}
```

In this case the state `Second` derive the variable `counter` from `First`.
The `entry` function can not be inherited directly. To still do this, you may
use `entry = Composer.entry`:

```sol
state First {
  int counter;
  entry {
    // content
  }
}

state Second : First {
  entry = First::entry;
}
```

Important to note is the necessary semicolon at the end of the line.

Multiple Inheritance is not supported.
