# functions

use with great care, it is not what you think

## definition

Define functions as follows: 
```
fn [alphanumeric identifier] (*args){ 
  // content
}
```
Example:

```
fn hello_world() {
  print("hello world");
  return;
}
```

### return

`return` defines the point(s) of exit of the function. <b>You can not return
values</b>. Instead use variables of the state. Therefore the `return` at the
end of the function can be implicit.

## keyword arguments

A function may have default values for functions and their values don't need to
be specified when calling (similar to python):

```
fn hello_world(str hello, str world="world") {
  println("{} {}", hello, world);
}
```

When calling the above function, you may do so in two ways: 
```
hello_world("hello");
// or
hello_world("hello", world="world");
```

