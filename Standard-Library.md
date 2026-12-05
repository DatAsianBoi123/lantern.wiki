Lantern standard library (std.la)

# Types

## `byte`

An 8-bit numeric type, mainly used to represent `str` characters. There is no current byte literal, but this is a planned feature.

## `int`

A 64-bit signed integer: `0`, `12`, `500`, etc.

### `int.abs(self: int) -> int`

Returns the absolute value of an integer.

### `int.max(self: int, other: int) -> int`

Returns the maximum value of two integers.

### `int.min(self: int, other: int) -> int`

Returns the minimum value of two integers.

### `int.as_float(self: int) -> float`

Converts an integer to a floating point number.

### `int.to_str(self: int) -> str`

Returns a string representation of an integer.

### `int.from_str(str: str) -> ?int`

Parses from a string to an integer.

### `(?int).or_throw(self: ?int, message: str) -> int`

Extracts an integer from an optional, or throws an exception if it is `none`.

## `float`

A 64-bit IEEE-754 floating-point number: `0.0`, `5.33`, `9.41`, etc.

### `float.abs(self: float) -> float`

Returns the absolute value of a float.

### `float.max(self: float, other: float) -> float`

Returns the maximum value of two floats.

### `float.min(self: float, other: float) -> float`

Returns the minimum value of two floats.

### `float.floor_div(self: float, other: float) -> int`

Computes the floor division between two floats.

*Technically this is more like truncated division.*

### `float.inverse(self: float) -> float`

Computes the multiplicative inverse of a float.

### `float.as_int(self: float) -> int`

Converts a float into an integer using truncation.

### `float.to_str(self: float) -> str`

Returns a string representation of a float.

### `float.from_str(self: float) -> ?float`

Parses from a string to a float.

### `(?float).or_throw(self: ?float, message: str) -> float`

Extracts a float from an optional, or throws an exception if it is `none`.

## `bool`

A boolean value: `true` or `false`.

### `bool.to_str(self: bool) -> str`

Returns a string representation of a bool.

### `bool.from_str(str: str) -> ?bool`

Parses from a string to a bool.

## `str`

An immutable array of bytes representing a string of characters.

Strings can be created by enclosing characters in double quotes: `"this is a string"`.
Strings can also contain various escape codes that are replaced with special characters:

- `\n` newline
- `\r` carriage return
- `\t` tab character
- `\\` literal `\` character
- `\"` literal `"` character

### `str.concat(self: str, other: str) -> str`

Concatenates two strings together, returning the resulting string.

### `str.eq(self: str, other: str) -> bool`

Checks for equality between two strings.

# Functions

## `print(str: str)`

Writes a string to the standard output and flushes.

## `println(str: str)`

Writes a string and a newline to the standard output and flushes.

## `write(str: str)`

Writes some bytes to the standard output.

## `flush()`

Flushes the standard output.

## `input() -> str`

Gets user input with the trailing newline removed.
