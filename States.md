# States

The core concept of sol.

## Definition

A state may be defined with the keyword `state` and an optional composite state
with a colon:
```
state MyState {
}

state MyState2 : MyState {

}
```

Necessary for every state is an `entry` function, which will be used as the main
function for a state. You may use a double colon to append a function to a state
```
MyState::entry(){
    print("hello world");
}
```
Here it is important to note, that the entry function is implicitely an infinite
loop, until a transition is called or the program exits. The above example would
therefore just infinetly print `hello world`. To exit the program manually, use
the `exit()` function which returns the integer given to it as the return code.

## State variables

To make life a little easier, you may define a variable outside of a function
to make it accessible to every function, including transitions within the state.
```
state MyState {
    int counter;
    entry {
        counter = 0;
    }
}
```
As variables are initialized upon definition with their predefined value, it is
not necessary to set them as in the example above.

### Global variables

Usually, substates can not access state variables from their superstate. If
you however need this behaviour, you may give a variable the `gloabl` modifier
so that the substate(s) may have read access. This reaches only one level deep,
to give the substate of the substate access, you need to assign a new global
variable in the first substate.
```
state Main {
    global int counter;
    entry {
        print(counter++);
    }
    state First {
        global int counterMain;
        entry {
            print(counter++);
            counterMain = counter;
        }
        state Second {
            entry {
                print(counter);
            }
        }
    }
}
```

## Important notes

When transitioning to another state and back, you will not be able to recover
the variables
