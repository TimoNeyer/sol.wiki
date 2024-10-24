# Types

## Basic types

|mnemonic|bit size|explanation|
|--|--|--|
|void|0|no value|
|bool|8 or 1|depending on usage the boolean can be constructed using one bit (e.g. in structs, state variable), but most of the time it will be a u8|
|u8|8|8 unsigned bits|
|i8|8|8 signed bits|
|chr|8|one character (ascii)|
|u16|16|16 unsigned bits|
|i16|16|16 signed bits|
|u32|32|32 unsigned bits|
|i32|32|32 signed bits|
|f32|32|32 bit IEEE754 floating point|
|u64|64|64 unsigned bits|
|i64|64|64 signed bits|
|int|64|same as i64|
|f64|64|64 bit IEEE754 floating point|
|float|64| same as f64|
|u128|128|128 unsigned bits|
|i128|128|128 signed bits|
|usize|sizeof pointer|unsigned integer the size of the biggest platform pointer|
|isize|sizeof pointer|signed integer the size of the biggest platform pointer|
|array|usize+u64|pointer to an array with stored length|
|str|usize+u64|array to chr array|
|String|<=usize|pointer to comptilation time known string|
|Union|size of largest member+min aligned bits to store active field|Basic Union|
|enum|min aligned size of number of members|Basic enum|
|struct|depends on fields|Basic struct|
|Optional|Union|Union of void and type|
|state|usize|reference to another state's entry function|
