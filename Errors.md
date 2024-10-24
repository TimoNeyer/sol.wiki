# Errors and error handling

## Define Errors

You can define an error collection like in zig

```sol
type MyError = error {
  MyError1,
  MyError2,
}
```

## returning Errors

A function can be defined as returning a value or an Error. This can be done with
a `!`. In front of the `!` you can specify the Error type by defining 