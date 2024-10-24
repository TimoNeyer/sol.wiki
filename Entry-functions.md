# The entry function

loop to infinity

## definition

Use `entry()` to define a default entry function for a state.

```sol
...
entry {
    print("hello world");
}
...
```

To specialize the entry function as to be used upon returning from a certain
state you may specify that with a `<-` Arrow:

```sol
...
entry <- myState {
    print("entry from myState");
}
...
```

the entry function is not able to take any parameters and
therefore does not require `()`.

### Important notes

The entry function is a conditionless loop which will not terminate if it is
not explicitly done.
