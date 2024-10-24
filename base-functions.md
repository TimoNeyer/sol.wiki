# Global functions

The integrated function core of sol

## print

`print(*args)` can be used to write variables of the same type to stdout without
a newline or other separation. Internally it calls the print function defined in
the type of the given variable. Therefore you can not print multiple variables
of different types with this function. This function is thread safe.

## println

`println(fmt: String, *args)` can be used to write a single line as string to
stdout. The Arguments are `fmt` (needs to be specified at compile time) and an unlimited number of other arguments
with an arbitrary type (requires the definition of the print function of the
type). Example:

```sol
str world = "world";
println("hello {}", world);
// or
println("hello {1}", 1=world); 
println("hello {})

```

The placeholder is a `{}` to just do that by position and use `{[alphanumeric identifier]}` to
use a different layout, which may be done using variables.

## errprint

Same as print but to stderr.

## assert

`assert([expression])` may be used to evaluate an Expression and throw an Error
if the condition does not return true.
