---
title: "C3 0.8.7 - A big heap of cleanup"
date: 2026-12-10
tags: ["release", "language-features", "compiler"]
authors:
  - lerno
slug: c3_0_8_7_a_big_heap_of_cleanup
---

C3 0.8.7 is now available. This release introduces an initial stab at a static analyser stage. It also adds `$featdef`, which lets libraries declare the features they can be configured with. Debug builds get faster by splitting large modules so they compile in parallel. Slices are now passed as a pointer and a length on every target, and the C backend now also supports MSVC and tcc. Finally, a long list of corner-case bugs were fixed, many of them found by systematically going through the language feature by feature.

## `$featdef`: declaring features

This addition was a must-have. Features are set with `-D NAME` and tested with `@feat(NAME)` or `$feat(NAME)`. The problem has been that nothing connected the two, so a typo on either side would silently make the feature always be off.

With 0.8.7, features are declared with `$featdef`:

```c3
<* Enables Wayland (on BSD / Linux) *>
$featdef WAYLAND;

<* Disables X11 (on BSD / Linux) *>
$featdef NO_X11;

<* Enable graphics *>
$featdef GFX_ENABLED = (MACOS | WIN32 | WASM) | ((LINUX | BSD) & (WAYLAND | !NO_X11));

module std::gfx @feat(GFX_ENABLED);
```

A plain `$featdef` declares a feature that can be switched on with `-D`. A feature defined with `=` is *derived*: it is computed from other features, and trying to set it with `-D` or `-U` is an error. This allows complex conditions to be aliased. Builtin features such as `WIN32` or `POSIX` work similarly to the derived features in that they can't be set or unset.

Testing a feature that has not been defined is now deprecated and gives a warning. The standard library has been updated to declare its features, e.g. `LOG_FULL_PATH`, `OLD_THREADPOOL` and the `std::gfx` ones above.

## Static analysis

C3 turns a lot of contracts into runtime checks in safe mode. It already performs some static analysis, but it has been modest. 0.8.7 adds static analysis as a separate pass. This feature will be fleshed out in 0.8.8, and this is just an early mention.

The pass is fast enough that it is on by default, but it can be turned off with `--static-analysis=no` or `"static-analysis": false` in the project.

## Faster compilation with module splitting

The C3 compiler generates code for each module on a separate thread, so the work is spread over every core – as long as the modules are roughly the same size. If they aren't, for example a single big module, with many generic instances, then it might end up compiling alone on one thread while the others sit idle, and the build can't finish faster than that one module.

In 0.8.7, large LLVM modules are split into several object files, so if this was your bottleneck you'll see a speedup around 0-15%.

Splitting is on by default for `-O0`, where compile time really matters. It can be manually turned on/off with `--split-modules=<yes|no>`.

## ABI changes

### Slices are passed as pointer and length

Slices used to be passed as a struct `struct { Type* ptr; size_t len; }`. 

If you imagine a C3 function like `fn void send_data(char[] data)`, this would in C look like:

```c
struct CharSlice {
    unsigned char *ptr;
    size_t len;
};
void send_data(struct CharSlice data);

...

// Usage
send_data((struct CharSlice){ ptr, len });
```

While not horrible, it's certainly not a pleasant API. From 0.8.7 and onwards, C3 instead splits the arguments into separate parameters:

```c
void send_data(unsigned char *ptr, size_t len);

...

send_data(ptr, len);
```

That this ABI is also more efficient on some platforms, such as Win64, is a nice side effect.

However, note that this doesn't change the ABI when returning a slice by value. In that case the resulting code is still unchanged, so `fn char[] get_slice()` still becomes `struct CharSlice get_slice();` in C.

### `float128` is dead

`float128` has been removed. It has limited hardware support, would unnecessarily add complexity to the compiler, and there is very little use for it as a builtin type. It's stayed unimplemented for 7 years. It's time to retire the keyword.

## Language changes

### Switches on types with `==`

A `switch` now works with types that implement the `==` overload:

```c3
struct Point { int x, y; }
fn bool Point.equals(self, Point other) @operator(==) => self.x == other.x && self.y == other.y;

const Point ORIGIN = { 0, 0 };

fn void test(Point p)
{
	switch (p)
	{
		case ORIGIN: io::printn("At the origin");
		default: io::printn("Somewhere else");
	}
}
```

### Stricter switches

As part of the work on switches, some additional errors are now detected:

- Duplicate `case` values are now detected for switches over `bool`, strings, floats, faults and pointers.
- A `case` after `default` in a switch evaluated as an if-chain can never be reached, and is now an error.
- A constant NaN `case`, which can never match, is an error.

### Overloads no longer fall back to the underlying type

A typedef that declares *some* of the `[]`, `&[]`, `[]=` or `len` overloads used to fall back to its underlying type for the ones it lacked. That made it easy to get a mix of the overload and the built-in behaviour without noticing. Now a type with any of these overloads only uses its overloads, so for example `foreach` over a typedef slice with only `[]` is an error that names the missing overload. Typedefs without any of these overloads still behave like their underlying type.

In the same spirit, `lengthof` no longer looks through inline struct members, matching what `foreach` does.

### Smaller things

- `.ordinal` works on enum vectors and `Enum::from_ordinal` accepts integer vectors (#2222).
- `$include` accepts absolute paths, e.g. `$include(env::PROJECT_PATH +++ "/foo.c3")`.
- A trailing `,` is allowed in `assert` (#3708).
- `@const` macros may no longer return `void?` since their semantics are fundamentally broken.

## Temporaries and evaluation order

A good number of fixes in this release are about writing to, or taking the address of, temporary values. Things like `ra()[1] = 7`, `&rv().y` or `ra()[0:2][0] = 1` were accepted but just changed a copy, and are now errors. `&&` on a typed constant also used to hand out a pointer to the constant's read-only storage instead of a fresh copy.

Evaluation order has been fixed in cases where it didn't conform to spec: assignment to vector elements, bitstruct fields and swizzles evaluated the left-hand side first, array comparisons were evaluated right to left, and in some cases arguments were not strictly evaluated left to right. These now all follow the documented order.

## Compiler improvements

### Smaller executables

Unused compiler runtime functions are now removed by the linker, and executables linked with `cc` are dead stripped. To keep the compiler runtime safe to strip, it can no longer contain thread locals, interfaces, `@dynamic` methods, `@init`/`@finalizer` functions or extern declarations, and its safety checks trap rather than calling the panic function. If you're on a platform which needs its own runtime, it can be replaced with `--compiler-rt-module`.

### Runaway generics

Generic code that keeps requesting new, deeper instances could previously hang the compiler. There is now a limit of 4096 instances that a single generic can spawn implicitly, which can be changed with `--max-generic-instances`. Errors for generics that are recursive due to grouping were also improved.

### Better debug info

Global variables can now be found by name in gdb (#3664), types carry their paths, `typeid` has updated debug info, and statement ends, implicit returns and contracts now get the correct locations.

### Command line and project additions

- `--override-project-version`, `--override-add-author` and `--override-add-author-email` set the version and authors from the command line, also for `init`, `init-lib` and `source-lib` (#3704). `init` templates now use `{{PROJECT_NAME}}`, `{{PROJECT_VERSION}}` and `{{AUTHORS}}` placeholders.
- `--extension` overrides the output file extension, it was previously only a project option.
- `--list-x86cpu-options` and `--list-x86cpu-option` list the CPU options enabled for each x86 CPU level.
- `--lsp2` works like `--lsp` but also outputs the length of each error's span.
- Docgen shows attributes as written, including `@if` and `attrmacro`s, and links `attrmacro`s to their definition.
- `-D LOG_FULL_PATH` makes logging print the full source path.
- On linux-x86 and netbsd-x86, small structs were returned in registers, which doesn't match the C ABI. In addition, the `x86-stack-struct-return` option was inverted breaking the C ABI on 32-bit x86 NetBSD and Linux. `--x86-stack-struct-return` and `--soft-float` are now also available as command line options.

## The C backend

The C backend continues to make progress. It now supports MSVC (`cl.exe`) and tcc, handles `int128` on compilers without a native 128-bit integer, gives `float16` and `bfloat` their real 16-bit layout and rounding, cross compiles with any C compiler for the target, and maps debug info back to C3 source lines and names. It also had its semantics, ABI and linkage brought much closer to the LLVM backend.

## Standard Library Updates

### New modules

- `std::math::ease` replaces `std::math::easing`. It contains the old easings and adds `quart`, `quint`, `smoothstep`, `smootherstep`, CSS-style `steps` and `cubic_bezier`. Unlike the old easings, they're computed to work on a normalized [0, 1]. 
- `std::math::linalg` is an experimental module for solving systems of linear equations.
- HKDF key derivation (`hkdf`, `hkdf_extract` and `hkdf_expand`) with SHA-1, SHA-256 and SHA-512 aliases.

### Other additions

- `math::uuid` supports version 7 uuids and parsing uuids from strings.
- `path::symlink`, `path::readlink` and `path::treadlink`.
- JSON marshaling supports `@Json("key")` to rename a member, `@JsonOmitEmpty`, pointers and `String` keyed maps.
- `std::encoding::csv` can remove quotes from quoted fields.
- `math::lerp` is now public, and `math::inverse_lerp` was added. These should be used with the new easings.
- `sort::select_nth` replaces `quickselect`, without returning an optional.
- `String.tokenize` with an empty split returns each character.

### nolibc

The no-libc math functions got a thorough review, comparing them against musl: `exp`, `log`, `pow`, `erf`, `lgamma`, `tgamma` and their float versions are now ports of musl, `sincos` is no longer a stub, and several functions that returned garbage for some inputs were fixed. The stdlib also works on bare-metal targets such as `elf-aarch64` and with other libcs like newlib.

## Fixes

A selection of the fixes, the full list is in the change log below:

- Overwriting a full array, like `{ .c = { 1, 2, 3 }, .c[2] = 7 };` would be lowered incorrectly.
- Passing some structs with padding or `float[<3>]` members by value on x64 crashed the compiler.
- `foreach` over a slice variable re-read the variable on every iteration, so reassigning it in the loop changed the elements visited.
- `@ensure` checked a returned variable after the function's defers could have changed it.
- `f()~ ?? x` dropped the call to `f`.
- Indexing a vector with a runtime index had no bounds check in safe mode.
- `/=` and `%=` on `ichar` and `short` didn't use integer promotion, so results could differ with optimization level.
- Constant folding fixes for negative pointer differences, `float16`/`bfloat` rounding, integer to float conversion and unions with anonymous members.
- `$defined` was a hard error instead of `false` in a whole range of cases.
- Windows: `process::spawn` mangled some arguments (#3687), and paths with non-ASCII characters broke `$embed`, `run`, `test` and `env::PROJECT_PATH` (#3693).
- `c3c init .` in an existing project appended to `project.json` before failing (#3696).
- Many crashes and hangs on invalid code were fixed, most of them found by systematically probing each language feature.

## Upgrading

Most code will compile unchanged, but these changes may require updates:

- C3 functions that pass slices need to be changed to the new ABI when called from C.
- `float128` is gone (although it was never properly supported, so this should not break working code).
- Projects that set `x86-stack-struct-return` will see the ABI change, as will 32-bit x86 Linux and NetBSD code returning small structs.
- Types with some, but not all, of the `[]`, `&[]`, `[]=` and `len` overloads no longer fall back to the underlying type. This would have yielded inconsistent results anyway.
- `lengthof` no longer looks through inline members. Before it would yield a result even if the `len` overload could not be found for `foreach`.
- Features should be declared with `$featdef`. Testing an undeclared feature gives a deprecation warning.
- A `case` after `default` in an if-chain switch, duplicate `case` values and NaN cases are errors.
- `std::math::easing` and `quickselect` are deprecated.
- The static analysis may find errors in code that previously compiled. If you hit a false positive, please file an issue – and in the meantime, `--static-analysis=no` turns it off.

## Thank yous

As always, this release wouldn't have been possible without the C3 community. Thank you to everyone who contributed code, reported issues, tested, and discussed.

Special thanks to sponsors who went the extra mile: andromeda-fp, Josh Ring and konimarti.

## PR contributors for this release

**Stdlib:**
gilgulgamesh, Joaquín Rodríguez, Manu Linares, Michael Pollind, Ricardo Tomasi, Vamsi.

**Compiler & toolchain:**
Epikest, konimarti, Manu Linares, Panagiotis Kokolis.

**CI/Infrastructure:**
JudahJL, Manu Linares, Michael Pollind.

## Change Log

<details markdown="1">
<summary>Click for full change log</summary>

### Changes / improvements
- A `case` after `default` is now an error in switches that are evaluated as an if-chain, since it cannot be reached.
- `@const` macros may no longer return `void?`.
- Unused compiler runtime functions are now removed by the linker, and executables linked with `cc` are dead stripped.
- Compiler-rt may not contain thread locals, interfaces, `@dynamic` methods, `@init`/`@finalizer` functions or extern declarations. Its safety checks trap instead of calling the panic function.
- Added `--compiler-rt-module` and the `compiler-rt-module` project option to override the compiler runtime module (default: `compiler_rt`).
- The C backend supports MSVC (`cl.exe`) and tcc, supports `int128` on compilers without a 128-bit integer, gives `float16` and `bfloat` their 16-bit layout and rounding, cross compiles with any C compiler for the target, and maps debug info to C3 source lines and names.
- Added `--max-generic-instances` to limit the number of instances a single generic can implicitly spawn (default: 4096).
- `[out]` or `[inout]` now detects more cases where pointers to constants were incorrectly used.
- A type that declares any of the `[]`, `&[]`, `[]=` or `len` overloads no longer falls back to its underlying type for the ones it lacks: `foreach`, indexing, `lengthof` and `.len` require the overload they need, e.g. `foreach` over a typedef slice with only `[]` is an error. Typedefs and constsets without these overloads still use their underlying type.
- `foreach` errors now name the missing overload.
- `foreach` over an array or vector no longer emits a bounds check for each element in safe mode.
- Improved debug info with paths on types.
- Improved static analysis.
- Docgen shows attributes as written, including `@if` and `attrmacro`s, on declarations, members, enum values, interface methods and parameters, and links `attrmacro`s to their definition.
- Added `--lsp2`: like `--lsp`, with the length of each error's span after its column.
- Added `--static-analysis` and the `static-analysis` project option to turn static analysis off (default: yes).
- Large LLVM modules can be split to improve compilation speed. It is enabled by default on -O0.
- Switches now support types that implement `==` overloads.
- Allow absolute paths for `$include`, e.g. `$include(env::PROJECT_PATH +++ "/foo.c3")`.
- Add `--list-x86cpu-options` and `--list-x86cpu-option` to list CPU options enabled for each x86 CPU level.
- Added `--override-project-version`, `--override-add-author` and `--override-add-author-email` to set the project version and add authors from the command line. They also apply to `init` and `init-lib`. #3704
- Authors added from the command line are merged with existing authors of the same name or e-mail, keeping the latest name and e-mail.
- `init` templates use `{{PROJECT_NAME}}`, `{{PROJECT_VERSION}}` and `{{AUTHORS}}` placeholders instead of `%s`.
- Source libraries built without a project include the version and authors in their manifest when they are overridden.
- Added `--soft-float` (x86/x64 only) and `--x86-stack-struct-return` (32-bit x86 only), matching the project options.
- Added `--extension` to override the output file extension, like the `extension` project option.
- `lengthof` no longer looks through inline struct members, matching `foreach`.
- Slice parameters are now passed as a pointer and a length on all targets.
- Allow logging to select full path with `-D LOG_FULL_PATH`.
- `.ordinal` works on enum vectors, and `Enum::from_ordinal` accepts integer vectors. #2222
- `float128` is removed.
- Allow trailing ',' in assert. #3708
- Add `$featdef` to define the definable features.
- Improve error messages when generics are recursive due to grouping.

### Fixes
- `nextcase x` in a `@jump` switch read `x` after the defers of the case had run.
- Overwriting a full array, like `{ .c = { 1, 2, 3 }, .c[2] = 7 };` would be lowered incorrectly.
- Evaluation order for array comparison was incorrectly right->left.
- A lambda created in a macro could be reused for a compile time argument with the same value but a different type.
- `foreach_r` over a type indexed by an enum, such as `EnumMap`, failed to compile.
- `$case` ranges were rejected when switching over a typedef of an integer.
- `$foreach` over a constant slice with designated elements, like `{ [2] = 7 }`, was rejected.
- `$defined` analysed a compound literal, `$reflect` or `$vaarg` passed as a `#` macro argument in the macro's scope instead of the caller's.
- A `void?` macro with only compile time parameters lost its optional, so `!`, `!!` and `@catch` on it were rejected.
- `$defined` on an out of range `$vaarg` index was an error instead of `false`.
- The alignment arguments of `$$memcpy`, `$$memmove`, `$$memset` are now correctly checked to be power-of-2.
- An enum switch with a non-constant `case` was counted as exhaustive when the other cases covered all but one value.
- `@jump` on an `ichar`, `char` or `short` switch could crash the compiler when the cases spanned more than half the type's range.
- `@str_replace` didn't work properly with an empty pattern.
- `String.replace` and `String.treplace` would never return on an empty pattern.
- Taking the address of a member through a constant array index, like `&g.arr[1]` or `&g[1].x`, was rejected in global and static initializers.
- `&p[1]` in a global initializer, where `p` is a non-constant global pointer, was accepted and then crashed the compiler.
- `f()~ ?? x` dropped the call to `f`, so its side effects never happened.
- Constant folding of a pointer difference gave a wrong result when it was negative, e.g. `(int*)4 - (int*)16`.
- `$eval` printed an "Unlocalized error" for a string with a type before `::`, like `"Col::GREEN"`, and could intern such a name as a plain identifier.
- Assignment to a vector element, bitstruct field or swizzle (and a slice, in the C backend) evaluated the LHS before RHS.
- An early exit, such as `foo()!` on a fault, in a subscript index or on either side of a vector element, bitstruct field, swizzle or slice assignment could crash the compiler.
- The address of a thread-local variable was incorrectly considered a compile time constant.
- Indexing a constant byte array always gave a `char`, so an `ichar[*]` element could be 255 and a typedef element type was lost.
- Fix error for `x <<= v`, with `v` a vector and `x` a scalar.
- A range `case` in a `typeid` switch crashed the compiler; it is now an error.
- `$defined` on an invalid `+++` with a string or bytes on the left, like `"a" +++ 1.0`, was an error instead of `false`.
- `...$vaarg[a..b]` crashed the compiler when a `^` start exceeded the number of arguments, hung when the end was before the start, and rejected a range ending at the last argument.
- A `&` body parameter, like `@body(int& a)`, was accepted and acted as a value parameter; it is now an error.
- Casting constant bytes to a wider integer or float array or vector used the target's signedness instead of the source's: `(int[<2>])(ichar[2])x"FF01"` gave `[<255, 1>]`.
- `while (bool b = true)` and the same declaration in a `for` condition dropped the declaration, so the compiler crashed or generated wrong code.
- Converting `int128::min` to `float` or `double` at runtime gave the wrong value.
- Passing a struct by value on x64 crashed the compiler when its second eightbyte was only padding, e.g. a struct with `@align(16)` holding a single `float`.
- Passing a union with a `float[<3>]` member by value on x64 hit an assert in codegen.
- Recursive interface declarations were not detected. #3655
- Slice to vector cast were broken when the element types were not the same.
- Casting a vector, array or slice with typedef elements was handled incorrectly and could cause a crash.
- A constant bool vector cast to an unsigned or narrower integer vector stored an out-of-range value for `true`.
- A constant vector cast to a vector of a typedef of `bool` stored integer elements, so `!X[0]` or `$if X[0]` on it failed.
- Modifying an ignored temp object like in `ra()[1] = 7` or `(c ? a : b)[0]++`, was accepted.
- Converting a constant struct to its `inline` member in a global or constant initializer crashed the compiler.
- Splatting a runtime struct or array into `#` parameters or raw varargs of a macro, like `@m(...p)`, crashed the compiler or produced wrong values.
- Using `void` as an enum associated-value type crashed the compiler instead of reporting an error. #3660
- `@ensure` checked a returned variable after the function's defers had changed it, instead of the value actually returned.
- `/=` and `%=` on `ichar` and `short` were not done with integer promotion, so `MIN /= -1` could give different results depending on optimization level.
- A `$vaarg` splat that expanded to nothing in a slice initializer, like `int[] x = { ...$vaarg };`, was rejected as a zero length array.
- A runtime value for a bitstruct field set through an array element or range in an initializer, like `Bits[2] b = { [1].x = t };`, crashed the compiler.
- A runtime value for a `@bigendian` bitstruct field set through a struct member in an initializer was stored without the byte swap.
- A ternary on unions could lose data stored in the padding of the union's largest member, like `(c ? a : b).wide[1]` on a union of `struct { ulong lo; ushort hi; }` and `ulong[2] wide`. #3662
- A raw-vararg splat in a macro call inside a `defer`, like `defer { foo(0, ...y); }`, crashed the compiler. #3661
- A member or method of an `inline` member accessed through an optional, like `ot.x` or `ot.sum()` on a `Top?`, was rejected.
- `b[^1] += 1` and `b[^1]++` on a type with `[]`/`[]=` overloads were rejected.
- Duplicate `case` values were not detected in `switch` statements on `bool`, strings, floats, faults and pointers.
- A constant NaN `case` value, which can never match, is now an error.
- `$defined(v.xy = {1, 2})` was false although assigning to a swizzle is valid.
- `$defined` of an ill-typed unary operator, `++`/`--` or compound assignment, like `$defined(-s)` or `$defined(x += s)` on a struct, was a hard error instead of false.
- `$defined` of a division or remainder by a constant zero, or a shift by a constant out of range, like `$defined(1 / FOO)` with `const int FOO = 0`, was a hard error instead of false.
- A default value for a method's self parameter, like `fn void Foo.bar(&self = null)`, was accepted.
- A `&` parameter on an interface method, like `fn void foo(int& a);`, was accepted and passed by value.
- A `nextcase` with an inner `defer` inside a `defer`, like `defer switch (0) { case 0: defer x(); nextcase 1; ... }`, crashed the compiler.
- A rethrow `!` in a macro called from a `defer` crashed the compiler.
- `++`, `--` or a compound assignment through a `[]`/`[]=` overload on an optional, like `ob[1]++` on a `Box?`, crashed the compiler.
- A `case` range covering 2^127 or more values in an `int128`/`uint128` switch, like `case 0..uint128::max:`, hung the compiler.
- A multi-component vector swizzle on an optional vector, like `optional_vector.xy`, lost its optional and crashed during code generation.
- A runtime property on an optional `typeid`, like `optional_type.size`, lost its optional and crashed during code generation.
- Corrected the FreeBSD `addrinfo` layout and `AF_MAX`/`PF_MAX` socket constants.
- `@volatile_load` and `mem::load` could lose union bytes stored in padding.
- Constant integer-to-float conversions could round twice and produce a different result from runtime conversion.
- Backtraces showed "source unavailable" when `addr2line` printed a discriminator.
- `float16` and `bfloat` conversions failed to link without libgcc, such as on Windows.
- Programs using the stdlib failed to compile for `elf-aarch64`.
- Printing crashed with a libc other than those of Linux, Darwin, the BSDs and Windows, such as newlib.
- Constant casts to `float16` and `bfloat` were only rounded to `float` precision, so `(float)(float16)70000.0` stayed 70000 instead of infinity.
- A runtime splat into a `@bigendian` bitstruct initializer, like `{ ...base, .f = true }`, produced wrong field values.
- Taking `&` of a vector component of a temporary, like `&rv().y` or `&(c ? a : b).y`, was accepted and pointed into a copy.
- Writing through a slice of a temporary array, like `ra()[0:2][0] = 1` or `&ra()[..][1]`, was accepted and changed a copy.
- Calling a local optional function pointer, like `Fn? f = &twice; f(3);`, was rejected.
- Indexing an optional struct through its `inline` member, like `Outer? o; o[1]`, was rejected.
- An out-of-range constant float vector cast to integer elements wasn't caught when the element type was a typedef or the source a constant slice, causing miscompilation or crash.
- Calling a function with a parameter after its varargs, like `fn void b(int... x, int a)`, with no arguments crashed the compiler.
- A builtin alignment above 0x1000_0000, like `$$unaligned_store(p, 0, 2147483648, false)`, crashed the compiler.
- Assigning to a macro method, like `x.hash = 0` or `(int){}.hash -= 0`, crashed the compiler.
- Assigning to a function method, like `f.m = &other`, gave a confusing type error, and `$defined` of it was true.
- An enum's `.ordinal` could be assigned to or have its address taken, like `c.ordinal = 2` or `&c.ordinal`.
- Enum associated values could be assigned to, like `c.val = 3` or `c.arr[0] = 9`, crashing at runtime.
- `$defined(&f.missing)` was a hard error instead of false.
- An optional vector or a bitstruct initialized with `unreachable()` before a runtime value, like `int[<2>]? x = { unreachable(), a() };`, crashed the compiler.
- A macro whose body was only `return;` hit an assert in the compiler.
- A named argument to a type property call, like `int::has_tag(x: 0)`, crashed the compiler.
- A `defer` coming from a compile-time statement used as the body of an `if`, `while` or `for`, like `if (x) $if true: defer {} $endif`, crashed the compiler.
- `foreach` and `foreach_r` now reject a raw `defer` as their body, like `while` and `for`.
- A method on a recursive alias, like `alias Aa = Aa; fn int Aa.x() {}`, made the compiler hang.
- An error inside a lambda body didn't fail the surrounding code, so a `$for` containing such a lambda kept iterating up to the max limit.
- Generic modules whose instances kept requesting new, deeper instances, like `alias Cc = Aa{ Aa{ Bb{ Ba } } };` inside module `a <Ba>`, made the compiler hang.
- Initializing a union member with a runtime value inside a `@packed` struct or union, like `(Ba){ { .b = a } }`, used the member's own alignment and hit an assert in the compiler.
- Declaring a `@noinit` variable of a struct that contains a slice of itself, like `struct Aa { Aa[] x; }`, crashed the compiler. A `@noinit` slice of a `@mustinit` type is now allowed, since a slice doesn't hold its elements.
- On 32-bit x86, returning a struct with a single `float` or `double` field crashed the compiler.
- On linux-x86 and netbsd-x86 (32 bit), small structs were incorrectly returned in registers, breaking C ABI.
- A struct literal built from compile-time values in a macro, like `(Aa){ $nodes[0].a }`, could keep a stale reference to a compile-time variable and crash the compiler when it was later reassigned.
- `foreach` over a slice variable re-read the slice on every iteration, so reassigning the variable in the loop body, like `foos = foos[1..]`, changed the elements visited and could index out of bounds. The slice is now evaluated once.
- Writing through a `foreach (&p : s)` loop variable to an `[in]` slice parameter, or reading through it from an `[out]` one, was not detected.
- `foreach` over a constset of pointers crashed the compiler.
- Assigning to an element of a dereferenced `[in]` pointer to an array, like `(*s)[0] = 1`, was not detected.
- `foreach (&v : *p)` with an `[out]` pointer `p` to an array incorrectly reported that `p` was read.
- `&&` on a typed constant, like `&&CA` for a `const int[3] CA`, returned the constant's own read-only storage instead of a temporary copy, also in global and `static` initializers.
- Slicing a typed constant with a runtime range, like `CA[i..]` or `CS[i..]` no longer creates a copy.
- Indexing a vector with a runtime index, like `v[i]`, `v[i] = x`, `v[i] += x` or `v[i]++`, had no bounds check in safe mode.
- `&&` in an enum associated value or a constant, like `enum Ff : (int* p) { A { &&3 } }`, created a new copy on every use.
- Regression: warning on MacOS for panic functions when linking. #3678
- Global variables could not be found by name in gdb. #3664
- Debug info for the second `static` of a macro expanded twice in one function referred to the first one's symbol.
- Typeid now has updated debug info. The end of a statement now gets a location.
- Contract debug info would be inlined to the wrong file.
- Implicit return would not get a debug location.
- In some cases, arguments were not strictly evaluated left to right.
- `&&a` would behave like `&a`, and incorrectly not take a temp address.
- Windows `process::spawn` mangled empty arguments, arguments with quotes and trailing backslashes. #3687
- Fix nolibc::ldexp results for subnormals and large exponents.
- nolibc fixup: `tan`/`tanf` read the reduced argument before it was computed; `sinf`/`cosf`/`tanf`/`sincosf` returned garbage for arguments below -9π/4, `sincos`/`sincosf` were stubs. `exp`, `expf`, `log`, `logf`, `pow`, `powf`, `erf`, `lgamma` and `tgamma` are now ports of musl. `erff`, `lgammaf`, `tgammaf`, `lgamma_r` and `lgammaf_r` were added to nolibc. `frexp`/`frexpf`/`ldexp`/`ldexpf` are no longer stripped when unused.
- Constant folding of structs/unions would break in some cases with anonymous members.
- The bytes after the active member of a constant union are now zero, as in C.
- Fix corner cases with hex and decimal string->float parsing.
- `&pp.a` or `pp.a = 4` with `Foo** pp`, auto-dereferenced twice.
- `#x.a`, `#x[i]`, `&#x.a` and `#x.a = v` in a macro behaved differently from the written-out expression when `#x` was a subscript.
- Taking the address of a single-element swizzle on an array element, like `&av[1].y`, crashed the compiler.
- `&get2()[1][1]` with `get2()` returned a pointer into a temporary. It is now an error.
- Slice assignment to an element of a type with `&[]`, like `l[1][0..1] = 9` on a `List{int[2]}`, was rejected.
- Assigning to an element of a multi-element swizzle, like `v.zw[0] = 3` or `v.zw.y = 4` is now an error.
- Refusing to link with the C compiler always claimed it was not found.
- A failure of the built-in linker printed `(null)` as the error.
- The RISC-V target replaced the given `--riscv-abi` with the one derived from the CPU.
- `$embed`, `compile-run`, `run`, `test` and `env::PROJECT_PATH` were wrong on Windows in a folder whose path has non-ASCII characters. #3693
- The `x86-stack-struct-return` project option was inverted: `true` returned small structs in registers. Projects that set it will change ABI.
- Any unary operator in `@feat(...)` was interpreted as a '!'.
- `lengthof` on an untyped list such as `{ 1, 2, 3 }` hit an assert. #3710
- `@noalias` was always placed on the first parameter, and was taken from whichever function first had the same function type.
- `@noalias` was rejected on a typedef of a pointer.
- `@noalias` on the parameters of a function type is now an error; it had no effect.
- `++` / `--` on a `bool` vector crashed the compiler, and on a `fault` or `typeid` vector it was accepted. #2222
- Casting a non-constant enum vector to an integer vector crashed the compiler.
- Casting an integer vector to an enum vector did not check the ordinals in safe mode.
- Casting a constant integer vector with an out-of-range ordinal to an enum vector hit an assert instead of giving an error.
- `-P` crashed on `extern const` declarations. #3594
- `c3c init .` in an existing project would append to `project.json` before failing. #3696
- An error inside an `if (catch x)` body could cause a "variable is unwrapped" error on later uses of `x`. #3659
- Zip `extract` now rejects overlapping entries (a zip bomb technique) with `OVERLAPPING_ENTRIES`, and STORE entries use their compressed size, like unzip. #3627

### Stdlib changes
- `atomic::fetch_add` and the other `fetch_*` macros now require the alignment to be at most `mem::MAX_MEMORY_ALIGNMENT`; `fetch_max` and `fetch_min` check it at all.
- `String.tokenize` and `String.tokenize_all` with an empty split now return each character.
- `quickselect` deprecated in favour of `sort::select_nth` which does not return an optional result.
- New easings module `std::math::ease`, with functions mapping `t` in [0, 1] to [0, 1]: Penner's easings (adding `quart` and `quint`), `smoothstep`, `smootherstep`, CSS-style `steps` and `cubic_bezier`, and `@clamped` for inputs outside [0, 1].
- `std::math::easing` deprecated in favour of `std::math::ease`.
- `math::lerp` is now public, and `math::inverse_lerp` added.
- Add `hkdf`, `hkdf_extract` and `hkdf_expand`, with SHA-1, SHA-256 and SHA-512 aliases.
- Zero intermediate keyed HMAC states in HMAC and PBKDF2.
- `std::encoding::csv` can remove quotes from quoted fields.
- Make `scalbn` generic.
- Add `nolibc::scalbnf` implementation.
- `math::uuid` now supports uuid version 7, and parsing uuids from strings.
- Added experimental `std::math::linalg` module.
- Add `path::symlink`, `path::readlink` and `path::treadlink`.
</details>

## Want To Dive Into C3?

Check out the [documentation](../../getting-started/introduction.md) or [download it and try it out](../../getting-started/prebuilt-binaries.md).

Discuss this post on [Reddit](https://www.reddit.com/r/programming/s/DEwDZbWxhe) or [Hacker News](https://news.ycombinator.com/item?id=50845746).

Have questions? Come and chat with us on [Discord](https://discord.gg/qN76R87).
