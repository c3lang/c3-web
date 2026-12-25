---
title: Generics
description: Generics
---

Generics allow you to create code that works with arbitrary types.

```c3
// If the module section is generic,
// then all its declarations are as well
module my_module <Type>;

// Parameterized struct
struct MyStruct
{
    Type a, b;
}

// Parameterized function
fn Type square(Type t)
{
    return t * t;
}
```

We can rewrite this with individual generic declarations.
`<Type>` makes a declaration generic, and `<.MyStruct>` makes `square` generic together with `MyStruct`, using the same parameters:

```c3
module my_module;

struct MyStruct <Type>
{
    Type a, b;
}

fn Type square(Type t) <.MyStruct>
{
    return t * t;
}
```

!!! note "New in 0.8.8"
    The `<.MyStruct>` syntax was added in 0.8.8. See [generic groups](#generic-groups) for how it works, and [what changed in 0.8.8](#what-changed-in-088) if you are updating older code.

Aliases can be individual generic declarations too:

```c3
alias Pair<Type> = Type[2];
```

### Parameter types

Generic parameters may be types or int, bool, enum and fault constants. In the case of types, they are written as if it was a regular type alias, e.g `Type`. Constant parameters are written as if they were constant aliases, e.g. `MY_CONST`, `COUNT` etc.

```c3
// TypeA, TypeB, TypeC are generic parameters.
module vector <TypeA, TypeB, TypeC>;
```

An example parameterized by a constant as well as a type:
```c3
module custom_type <Type, VALUE>;

struct Example
{
    Type[VALUE] arr;
}
```

From 0.8.8, a constant parameter may be given a type, which is written before the name:

```c3
module sized_buffer;

enum Mode { READ, WRITE }

struct Buffer <Type, usz SIZE, Mode MODE>
{
    Type[SIZE] arr;
}

fn void test()
{
    Buffer{int, 16, WRITE} buf;
    // Buffer{int, -1, WRITE} buf2;  ERROR: -1 cannot be converted to usz
    // Buffer{int, 16, 1} buf3;      ERROR: 1 cannot be converted to Mode
}
```

The argument is implicitly converted to the type, so `SIZE` is always a `usz` here, and the name of the enum can be left out. Without a type, any int, bool, enum or fault constant is accepted, and enum values must be written in full, e.g. `Mode.WRITE`.

The type of a constant cannot be another generic parameter, so `<Type, Type VALUE>` is not allowed.

### Using generic parameters

The code in a generic declaration uses the parameters as if they were types / constant aliases in the scope:

```c3
module foo_test <Type1, MY_CONST>;

struct Foo
{
   Type1 a;
}

fn Type1 test(Type1 b, Foo* foo)
{
   return foo.a + b + MY_CONST;
}
```

### Using generics

To use a generic function or type, we can either define an alias for it, or invoke it directly with its parameters:

```c3
import foo_test;

alias FooFloat = Foo {float, 3};
alias test_float = foo_test::test {float, 3};

...

FooFloat f;
Foo{int, 3} g;

...

test_float(1.0, &f);
foo_test::test{int, 3} (1, &g);
```

### Generic groups

!!! note "Changed in 0.8.8"
    This section describes 0.8.8 and later. Earlier versions grouped generics by their parameter names, see [what changed in 0.8.8](#what-changed-in-088).

Generic declarations belong to a *generic group*. When you use one member of the group, all of its members are instantiated together with the same parameters.

There are two ways to create a group:

1. A generic module section, such as `module abc <Type>;`. All generic declarations in that section form one group.
2. A generic declaration, such as `struct Foo <Type>`. The declaration gets a group of its own.

Every `<Type>` creates a *new* group, even if the parameter names are the same as those of another declaration.

To add a declaration to an existing group, use `<.Name>`, where `Name` is the declaration that created the group, or any declaration in the generic module section that created it:

```c3
module abc;

// Creates generic group 1
struct Foo <Type>
{
    Type a;
}

// Extends generic group 1, "Type" comes from Foo
fn Foo test1(Type b) <.Foo>
{
    return (Foo) { .a = b };
}

// Creates generic group 2, even though the parameter has the same name
fn Type test2(Type a) <Type>
{
    return a * a;
}

fn void main()
{
    // This will instantiate Foo and test1,
    // but not test2
    Foo{int} a;
}
```

An entire module section can be added to a group in the same way:

```c3
module abc <.Foo>;

// Both extend generic group 1
struct Bar { Foo foo; }
fn Type get(Bar* bar) => bar.foo.a;
```

Inside of a group, the other members are used without parameters, like `Foo` in `test1` above. Everywhere else the parameters must be given, even if they happen to have the same name (unless they can be inferred from the type being assigned to, such as in `Foo{int} f = (Foo) { 1 };`):

```c3
struct Baz <Type>
{
    Foo{Type} foo; // Baz is not in Foo's group, so just "Foo" is an error
}
```

Some things to keep in mind when using `<.Name>`:

- `Name` must be in the same module, but it may be in another file or module section (unless it is `@local`), and the order does not matter.
- `Name` must be the original declaration, it cannot refer to an extension. 
- The declaration cannot have a higher visibility than `Name`. For example, if `Name` is `@private`, then the declaration cannot be public.
- `<.Name>` cannot be used on a declaration inside of a module section that already has `<Type>` or `<.Other>`.
- A module section with `<.Name>` cannot have a `@require` — instead, place it where the group is created. The same goes for types, constants and variables with `<.Name>`: a `@require` on them is ignored. Functions and macros may have their own contracts as usual.
- Methods are always in the same group as their type, and don't use `<...>` at all.

#### `@init`, `@finalizer`, `@test` and `@benchmark`

Functions with `@init`, `@finalizer`, `@test` or `@benchmark` cannot create a 
generic group, since nothing would normally instantiate it. They can only be 
part of a group created by something else, and will then run once for every 
instantiation of the group:

```c3
struct Foo <Type>
{
    Type a;
}

// Runs once at startup for each different Foo{...} in the program
fn void setup() <.Foo> @init
{
    io::printfn("Using Foo{%s}", Type::name);
}

// ERROR: A function with '@init' cannot create a generic group
// fn void setup2() <Type> @init { ... }
```

#### What changed in 0.8.8

Before 0.8.8 there was no `<.Name>`. Instead, all generic declarations in a module with the same parameter names belonged to the same group, so `struct Foo <Type>` and `fn void bar() <Type>` were always instantiated together.

The compiler will not always give an error for older code that relied on this. Check these first:

- If a function with `@init`, `@finalizer`, `@test` or `@benchmark` is in a different generic module section than the code it belongs with, it silently stops running. Use `<.Foo>` on its section, where `Foo` is declared in the other one.
- If a `@require` on one declaration was meant to restrict other declarations, it no longer does. Add those declarations to its group.
- If you change `<Type>` to `<.Foo>` on a type, constant or variable that has a `@require`, that `@require` is silently ignored. Move it to `Foo`.

The rest will give errors:

- If a function with `@init`, `@finalizer`, `@test` or `@benchmark` has a `<Type>`, change it to `<.Foo>`.
- If a declaration uses another generic without giving any parameters, either add it to the group (change `<Type>` to `<.Foo>`) or give the parameters explicitly (change `Foo` to `Foo{Type}`). The latter also works in earlier versions.
- If a generic module is split into several sections that use each other, keep `<Type>` on the most visible section and use `<.Foo>` on the others, where `Foo` is a public declaration in the first. Any `@require` on the other sections must move to the first one.

The compiler option `--use-old-generics=yes`, or `"use-old-generics": true` in the project file, brings back the old grouping for code outside of the standard library.

### Generic contracts

Just like for macros, optional constraints may be added to improve compile errors:

```c3
<*
 @require $defined(TypeB b = 1, TypeC c = 1)
 @require $defined(TypeA a = (TypeB)1, TypeA a2 = (TypeC)1)
*>
module vector <TypeA, TypeB, TypeC>;

/* .. code  .. */
```

```c3
alias test_function = vector::test_func {Bar, float, int};

// This would give the error
// --> Parameter(s) failed validation:
//     @require "$defined(TypeA a = (TypeB)1, TypeA a2 = (TypeC)1)" violated.
```

A contract on a generic module section, or on the declaration that creates a [generic group](#generic-groups), applies to the entire group. It cannot be placed on a declaration that extends the group with `<.Foo>`. Contracts on generic functions and macros are different: they only apply to that particular function or macro, so they can be used on extensions as well (`<.Foo>` requires 0.8.8):

```c3
module foo;

<* @require Test::kind == TypeKind.SIGNED_INT *>
struct Foo <Test>
{
    Test a;
}

<* @require Test::size < 4 *>
macro Test testme(Test t) <.Foo>
{
    return t * 2;
}

fn void main()
{
    // This would trigger the generic contract, placed on Foo:
    // testme{float}(2.0f);
    // However this is fine, since
    // the macro contract is not checked unless invoked:
    Foo{long} x;
}
```

Note that functions, unlike macros, are checked as soon as they are instantiated. If `testme` was a function, then `Foo{long}` would be an error, because `Test::size < 4` is false no matter how `testme` is called.

### Methods on generic types

Methods can be added to generic types, extending all instantiations of the type and allowing the methods to access the type's generic parameters:

```c3
module foo;

struct Foo <Type>
{
    Type a;
}

module bar;
import foo, std::io;

fn Type Foo.add(self, Type b) => self.a + b;

fn void main()
{
    Foo{int} f1 = { 3 };
    Foo{double} f2 = { 3.4 };
    io::printn(f1.add(5));
    io::printn(f2.add(5));
}
```

We can also extend a particular instance, but in that case we do not access the parameterization.

```c3
module foo;
struct Foo <Type> { Type a; }

module bar;
import foo, std::io;

fn int Foo{int}.add(self, int b) => self.a + b;

// The below code would print "Error: 'Type' could not be found, did you spell it right?"
// fn Type Foo{int}.sub(self, Type b) => self.a - b; 

fn void main()
{
    Foo{int} f1 = { 3 };
    Foo{double} f2 = { 3.4 };
    io::printn(f1.add(5));
    // io::printn(f2.add(5)); ERROR - There is no field or method 'Foo{double}.add'
}
```
