# Substates

Another driving feature of sol

## concept

A state may be defined in another state (super state) so that it is able to
have read access to all the `global` attributes of the super state and be able
to call all the functions.

## definition

Either sub place the state in the block in the definition block of the super
state:

```text
state Main {
  entry {
    // content
  }
  state Secondary {
    entry {
      // content
    }
  }
}
```

You may also use the double colon notation to define the state to be a sub
state of the super state:

```text
state Main {
  entry {
    // content
  }
}
state Main::Secondary {
  entry {
    // content
  }
}
```

### entry functions

The entry function may be reused with the current scope:

```text
state Main {
  entry {
    // content
  }
}
state Main::Secondary {
  entry := Super.entry;
}
```

Important is the semicolon in this line, which is not required with the default
entry function definition
