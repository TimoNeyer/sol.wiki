# Transitions

the source of all good and evil

## concept

Transitions are the main concept of sol. It allow the targeted transition
between states.

## definition

A transition may be defined as follows

```
-> Newstate(*args){
    // content
}
```

The arguments may be used to change variables of the new state:
```
state Main {
    int value;
    entry {
        // content
    }
    -> Second(int test){
        Second.value2 = value - test;
    }
}

state Second {
    int value2;
    entry {
        // content
    }
}
```
