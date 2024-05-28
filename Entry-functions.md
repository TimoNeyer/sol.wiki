# The entry function

loop to infinity

## definition

Use `entry()` to define a default entry function for a state.
```
...
entry {
    print("hello world");
}
...
```

To specialize the entry function as to be used upon returning from a certain
state you may specify that with a `<-` Arrow:
```
...
entry <- myState {
    print("entry from myState");
}
...
```
the entry function is not able to take any parameters and will crash the
compilation otherwhise.
