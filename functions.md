# functions

Use with great care, it is not what you think

## definition

Define functions as follows:

```text
[pub|extern|export] fn [(identifier: pointer to instance of type to operate on)] [alphanumeric identifier] (*args){ 
  // content
}

```text
Example:

```text
fn hello_world() {
  print("hello world");
  return;
}
```

The syntax is similar to all C related programming languages. It is possible to
extend arbitrary types with functions, be it structs or even states with a go like
syntax using a pointer to an object in front of the function identifier.

## Arguments

The arguments definitions can have different strategies. Those being mutability,
necessity and optional.

### Mutability of function arguments

Per standard the function parameter are implicitly constants. This allows the
compiler to use a reference if necessary. Therefore to mutate a variable needs to
either be marked with `var` to explicitly have a copy of the original data.
To operate on the original data, you need to use pointers.

```text
pub fn mutate(x: var int) void {
  x += 2;
  print(x);
}

pub fn mutate2(x: *int) void {
  *x += 2;
  print(x);
}

pub fn mutate3(x: int) void {
  x += 2;                     // error: immutable function parameter changed
}
```

### Necessary and optional arguments

A function can have all sorts of arguments, where none to all of them can be necessary.
An argument is not necessary if there is a default value provided. Therefore, one
can overwrite this default or use it to make code more clean and abstract e.g.
edge-case handling from every-day use.

```text
pub fn print_hello_world(hello: str|String = "Hello", world: str|String = "World) void {
  println("{} {}", hello, world);
  return;
}
```

Can be called in multiple ways:

```text
print_hello_world(); // hello world
print_hello_world(hello="Hallo"); // Hallo world
print_hello_world(hello="Hallo", world="Welt"); // Hallo Welt
```
