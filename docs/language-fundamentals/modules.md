---
title: Modules
description: Modules
---


C3 groups functions, types, variables and macros into namespaces called modules. When doing builds, any C3 file must start with the `module` keyword, specifying the module. When compiling single files, the module is not needed and the module name is assumed to be the file name, converted to lower case, with any invalid characters replaced by underscore (`_`).

A module can consist of multiple files, e.g.

`file_a.c3`

```c3
module foo;

/* ... */
```

`file_b.c3`

```c3
module foo;

/* ... */
```

`file_c.c3`

```c3
module bar;

/* ... */
```

Here `file_a.c3` and `file_b.c3` belong to the same module, **foo** while `file_c.c3` belongs to **bar**.

## Details

Some details about the C3 module system:

- Modules can be arbitrarily nested, e.g. `module foo::bar::baz;` to create the sub module baz in the sub module `bar` of the module `foo`.
- Module names must be alphanumeric lower case letters, and may contain an underscore `_`.
- Module names are limited to 31 characters.
- Modules may be spread across multiple files.
- A single file may have multiple module declarations.
- Each declaration of a distinct module is called a *module section*.

## Importing Modules

Modules are imported using the `import` statement. Imports always *recursively import* sub-modules. A module can
use symbols from its parent modules and its sub-modules without importing them, but sibling modules must be imported
(see [Implicit Imports](#implicit-imports)).

`foo.c3`

```c3
module some::foo;
fn void test() {}
```

`bar.c3`

```c3
module bar;
import some;
// import some::foo; <- not needed, as it is a sub module to "some"
fn void test()
{
    foo::test();
    // some::foo::test() also works.
}
```

In some cases there may be ambiguities, in which case the full path can be used to resolve the ambiguity:

`abc.c3`

```c3
module abc;
struct Context
{
    int a;
}
```

`de.c3`

```c3
module de;
struct Context
{
    void* ptr;
}
```

`test.c3`

```c3
module test1;
import de, abc;
// Context c = {} <- ambiguous
abc::Context c = {};
```

## Implicit Imports

The module system will also implicitly import:

1. The `std::core` module (and sub modules).
2. Its parent modules and its sub-modules, whose symbols are visible without an import. E.g. the module `foo::abc` can use symbols from `foo` and `foo::abc::x`, and `foo` can use symbols from `foo::abc`. Sibling modules are *not* visible: `foo::abc` must use `import foo::cde;` to use `foo::cde`.

## Visibility

All files in the same module share the same global declaration namespace. By default a symbol is visible to all other modules.
To make a symbol only visible inside the module, use the `@private` attribute.

```c3
module foo;

fn void init() { .. }

fn void open() @private { .. }
```

In this example, the other modules can use the init() function after importing foo, but only files in the foo module can use open(), as it is specified as `private`.

It's possible to further restrict visibility: `@local` works like `@private` except it's only visible in the
local context.

```c3
// File foo.c3
module foo;
fn void abc() @private { }
fn void de() @local { }

// File foo2.c3
module foo;
fn void test()
{
    abc(); // Access of private in the same module is ok
    // de(); <- Error: function is local to foo.c3
}
```

## Overriding Symbol Visibility Rules

By using `import <module> @public`, it's possible to access another module´s private symbols.
Many other module systems have hierarchal visibility rules, but the `import @public` feature allows
visibility to be manipulated in a more ad-hoc manner without imposing hard rules.

For example, you may provide a library with two modules: "mylib::net" and "mylib::file" - which both use functions
and types from a common "mylib::internals" module. The two libraries use `import mylib::internals @public`
to access this module's private functions and type. To an external user of the library, the "mylib::internals"
does not seem to exist, but inside of your library you use it as a shared dependency.

A simple example:

```c3
// File a.c3
module a;

fn void a_function() @private { ... }

// File b.c3
module b;

fn void b_function() @private { ... }

// File c.c3
module c;
import a;
import b @public;

fn void test()
{
    // Error! a_function() is private
    a::a_function();

    // Allowed since `import b @public` allowed `b`
    // to "public" in this context.
    b::b_function();
}
```

*Note: `@local` visibility cannot be overridden using a "@public" import.*

## Changing The Default Visibility

In a normal module, global declarations will be public by default. If some other
visibility is desired, it's possible to declare `@private` or `@local` after the module name.
It will affect all declarations in the same section.

```c3
module foo @private;

fn void ab_private() { ... } // Private

module foo;

fn void ab_public() { ... } // Public

module bar;
import foo;

fn void test()
{
    foo::ab_public(); // Works
    // foo::ab_private(); <- Error, private method
}
```

If the default visibility is `@private` or `@local`, using `@public` sets the visibility to public:

```c3
module foo @private;

fn void ab_private() { ... }        // Private
fn void ab_public() @public { ... } // Public
```

## Linker Visibility and Exports

A function or global prefixed `extern` will be assumed to be linked in later.
An "extern" function may not have a body, and global variables are prohibited
from having an init expression.

The attribute `@export` explicitly marks a function as being exported when
creating a (static or dynamic) library. It can also change the linker name of
the function.

## Using Functions and Types From Other Modules

As a rule, functions, macros, constants, variables and types in the same module do not need any namespace prefix. For imported modules the following rules hold:

1. Functions, macros, constants and variables require *at least* the (sub-) module name.
2. Types do not require the module name unless the name is ambiguous.
3. In case of ambiguity, only so many levels of module names are needed as to make the symbol unambiguous.


```c3
// File a.c3

module a;

struct Foo { ... }
struct Bar { ... }
struct TheAStruct { ... }

fn void a_function() { ... }

// File b.c3

module b;

struct Foo { ... }
struct Bar { ... }
struct TheBStruct { ... }

fn void b_function() { ... }

// File c.c3
module c;
import a, b;

struct TheCStruct { ... }
struct Bar { ... }

fn void c_function() { ... }

fn void test()
{
    TheAStruct stA;
    TheBStruct stB;
    TheCStruct stC;
    // Name required to avoid ambiguity;
    b::Foo stBFoo;
    // Will always pick the current module's
    // name.
    Bar bar;
    // Namespace required:
    a::a_function();
    b::b_function();
    // A local symbol does not require it:
    c_function();
}
```

This means that the rule for the common case can be summarized as

> Types are used without prefix; functions, variables, macros and constants are prefixed with the sub module name.


## Module Sections

A single file may have multiple module declarations, even for the same module. This allows us to write
for example:

```c3
// File foo.c3
module foo;
fn int hello_world()
{
    return my_hello_world();
}

module foo @private;
import std::io;         // The import is only visible in this section.
fn int my_hello_world() // @private by default
{
    io::printn("Hello, world\n");
    return 0;
}

module foo @test;
fn void test_hello() // @test by default
{
    assert(hello_world() == 0);
}
```

## Versioning and Dynamic Inclusion

!!! warning "Not implemented"
    This section describes a planned feature that may significantly change.
    The compiler currently rejects `@dynamic` on anything but methods, and
    `@available` does not exist.

When including *dynamic* libraries, it is possible to use optional functions and globals. This is done using the
`@dynamic` attribute.

An example library could have this:

`dynlib.c3i`

```c3
module dynlib;
fn void do_something() @dynamic(4.0)
fn void do_something_else() @dynamic(0, 5.0)
fn void do_another_thing() @dynamic(0, 2.5)
```

Importing the dynamic library and setting the base version to 4.5 and minimum version to 3.0, we get the following:

`test.c3`

```c3
import dynlib;
fn void test()
{
    if (@available(dynlib::do_something))
    {
        dynlib::do_something();
    }
    else
    {
        dynlib::do_something_else();
    }
}
```

In this example the code would run `do_something` if available
(that is, when the dynamic library is 4.0 or higher), or
fallback to `do_something_else` otherwise.

If we tried to conditionally add something not available in the
compilation itself, that is a compile time error:

```c3
if (@available(dynlib::do_another_thing))
{
    // Error: This function is not available with 3.0
    dynlib::do_another_thing();
}
```

Versionless dynamic loading is also possible:

`maybe_dynlib.c3i`

```c3
module maybe_dynlib;
fn void testme() @dynamic;
```

`test2.c3`

```c3
import maybe_dynlib;
fn void testme2()
{
    if (@available(maybe_dynlib::testme))
    {
        dynlib::testme();
    }
}
```

This allows things like optionally loading dynamic libraries on the
platforms where this is available.

## Textual Includes

### `$include`

It's sometimes useful to include an entire file, doing so employs the `$include` function.
Includes are only valid at the top level.


File `Foo.c3`
```c3
module foo;
import std::io;

$include("Foo.x");

fn void test()
{
    io::printf("%d", testX(2));
}
```

File `Foo.x`
```c3
fn int testX(int i)
{
    return i + 1;
}
```

The result is as if `Foo.c3` contained the following:

```c3
module foo;
import std::io;

fn int testX(int i)
{
    return i + 1;
}

fn void test()
{
    io::printf("%d", testX(2));
}
```

The include may use an absolute or relative path, the relative path is always relative to the source file in which the include appears.

Note that to use it, the **trust level** of the compiler must be set to at least 2 with
the `--trust` option (i.e. use `--trust=include` or `--trust=full` from the command line).

### `$exec`

An alternative to `$include` is `$exec` which is similar to include, but instead includes the output of an external
program as the included text.

An example:
```c3
import std::io;

// On Linux or MacOS this will insert 'String a = "Hello world!";'
$exec("echo", { "String a = \\\"Hello world!\\\"\\;" });

fn void main()
{
	io::printn(a);
}
```

`$exec` can take in 1 to 3 arguments:
- `command`/`scriptname` (`String`)
- `args` (`String[]`): arguments passed on commandline to the command/script
- `stdin` (`String`): text that the command/script can read from stdin

Using `$exec` requires **full trust level**, which is enabled with `--trust=full` from the command line.

`$exec` will by default run from the `/scripts` directory for projects, for non-project builds,
the current directory is used as well.

#### `$exec` Scripting

`$exec` allows a special scripting mode, where one or more C3 files are compiled on the fly and
run by `$exec`.

```c
import std::io;

// Compile foo.c3 and bar.c3 in the /scripts directory, invoke the resulting binary
// with the argument 'test'
$exec("foo.c3;bar.c3", { "test" });

fn void main()
{
	...
}
```

## Non-Recursive Imports

In specific circumstances you only wish to import a module *without* its submodules.
This can be helpful in certain situations where otherwise unnecessary name-collisions
would occur, but should not be used in the general case.

The syntax for non-recursive imports is `import <module_name> @norecurse;` for example:
```c3
// Non-recursive import
import mylib @norecurse;

// Normal import
import mylib;
```

For example only importing "mylib" into "my_code" and not wishing to import "submod".

```text
my_code
└── mylib
    └── submod
```

```c3
module mylib;
import std::io;
fn void only_want_this()
{
    io::printn("only_want_this");
}

module mylib::submod;
import std::io;
fn void undesired_fn()
{
    io::printn("undesired_fn");
}

module my_code;
// Using Non-recursive import undesired_fn not found
import mylib @norecurse;

// Using Recursive import undesired_fn is found
// import mylib;

fn void main()
{
    mylib::only_want_this();
    submod::undesired_fn(); // This should error
}
```

!!! note
    You can import multiple modules in one line:
    ```c3
    import lib1, lib2;
    ```
    `@norecurse` can be applied to one of those imports individually:

    ```c3
    import lib1 @norecurse, lib2;
    ```
    Here only `lib1` is imported non-recursively and `lib2` is imported normally, recursively.

## Module Aliasing

When working with deeply nested module paths, `alias` can create a custom short name for qualified access:

```c3
module myapp;
import std::math::geometry::bounding_box;

alias bb = module std::math::geometry::bounding_box;

fn void main()
{
    // Without the alias, path-shortening already allows:
    bounding_box::BoundingBox{int} a;

    // The alias provides an even shorter custom name:
    bb::BoundingBox{int} b;
}
```

A module alias may be used wherever a module path is expected in qualified-name expressions.

!!! note
    Unlike other aliases, module aliases have `@local` visibility by default — they are only visible
    within the current module section.
