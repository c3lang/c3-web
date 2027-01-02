---
title: Strings
description: Strings
---
In C3, multiple string types are available, each suited to different use cases.

### `String`

```c3
typedef String @constinit = inline char[];
```

`String` is the standard type for text. It is a slice of `char` with an
implicit UTF-8 meaning, so it supports slicing, comparison and `.len`
(the length in bytes, not characters).

- A `char[]` is the same underlying slice, but carries no encoding
  meaning: it is just bytes.

!!! caution
    A `String` or `ZString` created from a string literal, e.g. `String s = "abc";`, refers to constant data.
    Writing to it is undefined behaviour. Use an array, e.g. `char[4] s = "abc";`, to get a modifiable copy.
    See [Modifying string literals](../language-fundamentals/basic-types-and-values.md#modifying-string-literals).


### `ZString`

```c3
typedef ZString @constinit = inline char*;
```

- `ZString` is used when working with C code, which expects null-terminated C-style strings of type `char*`.
It is a `typedef` so converting to a `ZString` requires an explicit cast. This helps to remind the user to check there is appropriate `\0` termination of the string data.


!!! caution
    Ensure the terminal `\0` when converting from `String` to `ZString`.

#### `WString`

```c3
typedef WString @constinit = inline Char16*;
```

- The `WString` type is similar to `ZString` but uses `Char16*`, typically for UTF-16 encoded strings. This type is useful for applications where 16-bit character encoding is required.

#### `DString`

```c3
typedef DString (OutStream) = void*;
```

- `DString` is a dynamic string builder that supports various string operations at runtime, allowing for flexible manipulation without the need for manual memory allocation.
