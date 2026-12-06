# The Prism language

Prism is a small, statically typed language. If you know Java, Rust or Go,
most of it will look familiar. This document is the complete reference; the
exact syntax is in the [grammar](grammar.md), and [`examples/`](../examples)
has complete programs.

Two things set Prism apart, and both matter for the problem:

- **Ordinary values never change.** Structs, enums, tuples, lists and maps are
  values, like numbers. "Changing" a field builds a new struct. Two values are
  equal when their contents are equal.
- **`ref<T>` is the only thing with identity.** A ref is a mutable cell
  holding a `T`. Two refs are equal only when they are the same ref. Refs are
  the only way to share data or build a cycle.

## A first program

```
type Point {
    x: int;
    y: int;
}

fn norm1(p: Point): int {
    abs(p.x) + abs(p.y)
}

fn main() {
    var p: Point = Point { x: 3, y: -4 };
    println("norm1 = " + int_to_string(norm1(p)));
}
```

`prism run FILE` type-checks the whole file, then calls `main`, which must
be declared as `fn main()`, with no parameters and no result. `prism check
FILE` only type-checks, so a file without `main`, such as a solution to the
problem, can be checked too.

## Types

| Type | Values | Notes |
| --- | --- | --- |
| `int` | 64-bit signed integers | Overflow is a runtime error, never a wrap |
| `bool` | `true`, `false` | |
| `string` | Text | |
| `()` | The single value `()` | What a function without a result returns |
| `(T, U, ...)` | Tuples of two or more values | |
| `S` | A struct declared with `type S { ... }` | |
| `E` | An enum declared with `type E enum { ... }` | |
| `list<T>` | An ordered sequence of `T` | |
| `map<K, V>` | Keys of type `K` mapped to values of type `V` | `K` is `int`, `bool` or `string` |
| `T?` | A `T`, or `nil` | `T` itself cannot be optional |
| `ref<T>` | A mutable cell holding a `T` | The only type with identity |
| `any` | Any value, together with its type | See "The type `any`" |
| `reflect::Type` | A description of a type | See "Reflection" |
| `io::Writer`, `io::Reader` | The output and input streams | See "Streams" |

Every type except `ref<T>` and the streams is immutable. There are no
classes, interfaces, generics, closures or global variables.

A type has at most 256 parts, counting every type named inside it:
`map<string, list<int>>` has four, and a struct or enum counts as one,
whatever its fields. A larger type is an error, whether the program writes
it or a variable would get it from its initializer, as the last one does in
a long run of `var b = (a, a); var c = (b, b); ...`.

## Declarations

A file is a list of struct, enum and function declarations, in any order.

Structs, enums and functions share one set of names, so no two of them may
have the same name. Within a declaration, fields, variants and parameters
must each have a different name. A function cannot take the name of a
built-in function such as `len`. A variable or parameter cannot take the
name of a struct or enum, but it may share a name with a function, since
functions are not values: `var len = len(xs);` is allowed.

### Structs

```
type Person {
    name: string;
    age: int;
    email: string?;
}
```

Fields are separated by `;`, and the `;` after the last field and after the
closing `}` can be left out. A struct literal must give every field, in any
order:

```
var ada: Person = Person { name: "Ada", age: 36, email: nil };
```

### Enums

An enum value is exactly one of its variants. A variant may carry one value,
its payload; use a tuple or a struct to carry more.

```
type Shape enum {
    Circle(int),
    Rect((int, int)),
    Empty,
}

var a: Shape = Shape.Circle(5);
var b: Shape = Shape.Rect((3, 4));
var c: Shape = Shape.Empty;
```

Enum values are taken apart with `match` (see "Match").

### Recursive types

A struct or enum can contain itself only through `?`, a list, a map, a ref or
an enum variant:

```
type Tree {
    value: int;
    children: list<Tree>;
}

type IntList enum {
    Cons((int, IntList)),
    Nil,
}
```

A field `inner: A` directly inside `type A` is an error, because no value of
`A` could ever be finished. So is a field `b: B` in `type A` when `B` has a
field of type `A`, and so is a tuple that contains the struct itself. For
the same reason, an enum needs at least one variant, and at least one
variant that does not need another value of the enum: `type E enum { V(E) }`
is an error.

### Functions

```
fn add(a: int, b: int): int {
    a + b
}

fn greet(name: string) {
    println("hello, " + name);
}
```

A function's result is the value of its body (see "Blocks"), or the value
given to `return`, which leaves the function at once. A function without a
result type returns `()`.

A function with a result type other than `()` must end with a value, or
never reach its end. A `;` after its last expression throws the value away,
which is an error there, even when the result type is `any`.

A function without a result type throws away the value of its body, if it
has one, so `fn log(n: int) { f(n) }` is allowed even when `f` returns an
`int`.

`return`, `break`, `continue` and a call to `panic` never produce a value, so
they fit wherever a value of any type is expected, such as a variable, as in
`var n: int = panic("not written yet");`, or one arm of a `match`:

```
var size = match s {
    Shape.Circle(r) => r,
    Shape.Empty => return 0,
    _ => panic("unexpected shape"),
};
```

A body that never reaches its end needs no value either. A block never
finishes when one of its statements never finishes; a `while true` loop with
no `break` in it never finishes; and an `if` or `match` never finishes when
none of its branches does. So both of these are complete functions:

```
fn first(xs: list<int>): int {
    for x in xs {
        return x;
    }
    panic("empty list")
}

fn sign(n: int): int {
    if n < 0 { return -1 } else { return 1 }
}
```

`break` and `continue` can only be used inside a `while` or `for` loop.

Arguments are values, so a function cannot change its caller's variables. It
can change the contents of a ref it is given.

## Statements

```
var x: int = 5;            // declare, with a type
var y = x + 1;             // declare; the type is that of the initializer
x = x * 2;                 // assign to a local variable or parameter

var q, var r = (17 / 5, 17 % 5);   // declare two names from a tuple
x, y = (y, x);                     // assign two existing variables at once
var first, _ = pair;               // keep one part, discard the other

while x > 0 {
    x = x - 1;
}

for item in items {        // over a list, first to last; only lists
    ...
}

for (key, value) in entries(ages) {
    ...
}

break;  continue;  return x;  return;
```

Every name in an assignment says for itself whether it is new: `var x`
declares `x`, a bare `x` assigns an existing variable, and `_` discards that
part. So `var a, b = pair;` declares `a` but assigns the existing `b`; to
declare both, write `var a, var b = pair;`. A type written after the names is
the type of the whole right side: `var a, var b: (int, string) = pair;`.

The right side is evaluated completely before anything is assigned, which is
what makes `x, y = (y, x);` a swap.

The type of a new variable can be left out unless the right side is `nil`,
`[]` or `{}`, which do not say what type they are. Each of the three takes
its type from where it is used: the variable, field or parameter it goes to,
the other side of an `==`, or the branches and elements beside it. Where
nothing gives it one, as in `var x = nil` or `len([])`, the program is
rejected.

A name declared in a block is visible from its declaration to the end of the
block. Declaring a name that is already visible, including a parameter, is an
error. Names bound by patterns, in a `match` arm or a `for` loop, follow the
same rule, and one pattern cannot bind the same name twice. Two blocks side
by side may each declare the same name.

## Blocks, `if` and `match`

A block is a list of statements and expressions. When the last item is an
expression without a `;` after it, that expression is the block's value;
otherwise the block's value is `()`. A function's body is a block, so its last
expression is its result:

```
fn area(w: int, h: int): int {
    var a = w * h;
    a
}
```

A `;` after a statement or expression can always be left out, and only
matters on a block's last item, where it throws the value away. Without
semicolons, an expression goes on to the next line whenever it can: a line
that begins with `-`, `(` or `[` continues the line before it. End the earlier
line with `;` when you mean two separate expressions. The examples write `;`
after every statement except a block's value.

`if` and `match` are expressions too, so they can produce a value:

```
var sign = if x < 0 { "negative" } else if x == 0 { "zero" } else { "positive" };
```

An `if` without an `else` has the value `()`, whatever its block gives. That
`()` is a value like any other: where an `any` is expected, it becomes one.
When an `if` or `match` produces a value, every branch must produce one of
the same type. A branch that gives a `T` and another that gives `nil` or a
`T?` together give a `T?`.

Conditions take no parentheses. In the condition of an `if` or `while`, the
list of a `for` and the value of a `match`, a struct or map literal must be
wrapped in parentheses, so that its `{` is not read as the start of the body:

```
if p == (Point { x: 0, y: 0 }) { ... }
```

### Match

`match` compares a value with a list of patterns, top to bottom, and evaluates
the arm of the first one that fits:

```
fn area(s: Shape): int {
    match s {
        Shape.Circle(r) => 3 * r * r,
        Shape.Rect((w, h)) => w * h,
        Shape.Empty => 0,
    }
}
```

| Pattern | Fits | Binds |
| --- | --- | --- |
| `_` | Anything | Nothing |
| `name` | Anything | `name` to the value |
| `42`, `-1`, `"text"`, `true`, `nil` | That exact value | Nothing |
| `(p1, p2, ...)` | A tuple whose parts fit `p1`, `p2`, ... | What the parts bind |
| `E.V` | Variant `V` of enum `E`, which has no payload | Nothing |
| `E.V(p)` | Variant `V` of enum `E`, whose payload fits `p` | What `p` binds |

A name in a pattern binds a new variable, so it cannot stand for a variant:
on a `Shape`, the pattern `Empty` would fit every shape. A name that is a
variant of the enum being matched at that place is an error; write
`Shape.Empty`.

A `match` must cover every value its input could have. The checker rejects
one that does not, and names a value that no arm fits. Use `_` to cover the
rest. An arm that can never be reached, because the arms above it already
cover every value it fits, is also an error; this catches a `_` placed
before other arms.

A `match` on a `T?` takes `nil` and the patterns for a `T`: on an `int?`,
`5` fits the value 5 and `n` fits anything, `nil` included. A name bound by a
pattern has the type of the value it fits, so after an arm for `nil`, `n` is
still an `int?`. Values of structs, lists, maps, refs, `any` and the
reflection declarations have no patterns of their own: only a name or `_`
fits them. To take apart an `any`, match on `reflect::type_of(x)`.

Tuple patterns also work in `for`, as long as they cannot fail: they may
contain names, `_` and other tuple patterns, but no literals or variants.

## Expressions

Operators, from lowest precedence to highest:

| Operators | Meaning |
| --- | --- |
| `:=` | Update: a copy with one part replaced |
| `??` | Optional fallback |
| `or` | Logical or, short-circuit |
| `and` | Logical and, short-circuit |
| `==` `!=` `<` `<=` `>` `>=` | Comparison; does not chain |
| `+` `-` | Addition, subtraction, string concatenation |
| `*` `/` `%` | Multiplication, division, remainder |
| `as` | Checked conversion out of `any` |
| `!` `-` (prefix) | Logical not, negation |
| `.f` `.0` `[i]` `!` `(...)` (postfix) | Field, tuple part, index, unwrap, call |

Operands, arguments and the parts of a literal are evaluated left to right,
as written; for a struct literal, that is the order the fields are written
in, not the order they are declared in.

`/` rounds toward zero and `%` takes the sign of its left side. Dividing by
zero is a runtime error. The smallest `int`, `-9223372036854775808`, divided
by `-1` overflows, which is an error; its remainder by `-1` is 0. `<` and
friends compare `int`s only.
`+` adds `int`s or joins `string`s; it does not convert one into the other.

`t.0`, `t.1`, ... are the parts of a tuple, counting from 0.

## Values and equality

Every value except a ref behaves like a number: assigning it, passing it or
storing it never lets two variables affect each other.

```
var p: Point = Point { x: 1, y: 2 };
var q: Point = p;
q = q.x := 10;      // q is Point { x: 10, y: 2 }; p is unchanged
```

`a.f := v` is a copy of `a` with field `f` replaced by `v`. It also works on
tuple parts, list elements and map entries, and on paths through several of
them:

```
var poly2 = poly.points[0].x := 5;   // copies poly, its list and that point
var ages2 = ages["alan"] := 41;      // adds or replaces a map entry
var pair2 = pair.1 := "two";
```

`:=` builds a new value and leaves the old one as it was; assign the result
to keep it. A `:=` whose result is thrown away, as in the statement
`p.x := 10;`, is an error. Updating a list or map does not copy all of it,
so `append` and `:=` stay cheap on large collections.

`==` compares values by their contents, all the way down: structs field by
field, enums by variant and then payload, tuples part by part, lists element
by element in order, and maps by their keys and the values under them. The one
exception is `ref<T>`, which compares by identity. Two `any` values are equal
when they hold the same type and equal values.

Both sides of `==` must have a type in common: the same type, or a `T` and a
`T?`, or `nil` and a `T?`. Comparing `nil` with a type that is not optional
is an error, since the answer is always the same. Streams cannot be
compared.

## Optionals

A `T?` holds either a `T` or `nil`. A `T` can be used wherever a `T?` is
expected.

```
var found: int? = nil;
found = 7;

var n: int = found ?? 0;      // the value, or 0 if it is nil
var m: int = found!;          // the value; a runtime error if it is nil
if found != nil { ... }
```

`!` and `??` work only on optionals; on a value that can never be `nil` they
are errors. The fallback after `??` may be a `T` or another `T?`: `a ?? b ??
0` tries `a`, then `b`, then gives `0`, and `x ?? panic("missing")` stops the
program when `x` is `nil`.

The last fallback may also be `return`, `break` or `continue`, to leave when
the value is `nil`:

```
var n = found ?? return nil;    // n is an int; a nil leaves the function
var m = found ?? continue;      // in a loop: go on to the next turn
```

A `return` there takes the rest of the expression as its value, as it does
anywhere: `a ?? return b ?? c` returns `b ?? c`. Write the `;` after a
`return` that has no value: without it, an expression on the next line is
read as the value.

A `T` becomes a `T?` only as a whole value, never inside another value: a
`list<int>` is not a `list<int?>`. A literal takes its parts' types from
where it is used, though, so `[1, nil]` is a valid `list<int?>`. A list, map
or tuple literal also takes them from the value it is compared with or is
the fallback for: when `xs` is a `list<int?>`, `xs == [1, 2]` is allowed, and
when `o` is a `list<int?>?`, so is `o ?? [1, 2]`.

## Refs

A `ref<T>` is a cell holding a `T` that can be read and replaced. Refs are how
Prism expresses sharing: copying a ref copies the handle, not the cell, so
every copy sees the same contents.

```
var counter: ref<int> = ref(0);    // a new cell holding 0
set(counter, get(counter) + 1);    // replace its contents
println(int_to_string(get(counter)));   // 1
```

| Function | Meaning |
| --- | --- |
| `ref(v: T): ref<T>` | A new cell holding `v` |
| `get(r: ref<T>): T` | The current contents |
| `set(r: ref<T>, v: T)` | Replace the contents |
| `id(r: ref<T>): int` | A number that identifies the cell |

`a == b` on refs is true only when both are the same cell, whatever they hold.
`id(r)` is an `int` that no other ref in the same run shares, meant for use
as a map key. A run numbers its refs from 0 in the order it creates them,
those made by `reflect::make_ref` included, and a ref keeps its number for as
long as it exists.

A value that contains a ref still compares by contents, with the ref compared
by identity. A cycle must pass through a ref:

```
type Node {
    value: int;
    next: ref<Node?>;
}

var link: ref<Node?> = ref(nil);
var node: Node = Node { value: 1, next: link };
set(link, node);   // node.next now leads back to node
```

## The type `any`

An `any` holds a value together with the type it had when it was put in. Any
value can be used where an `any` is expected, except an `io::Writer` or
`io::Reader`:

```
var a: any = 5;                   // holds an int
var b: any = Point { x: 1, y: 2 };
var c: any = found;               // holds an int? (found was declared int?)
```

`as` takes a value back out. It succeeds only when the stored type is exactly
the type asked for, and is a runtime error otherwise:

```
var n: int = a as int;     // 5
var p: Point = b as Point;
var o: int? = c as int?;
var bad: int = c as int;   // runtime error: c holds an int?, not an int
```

`nil` alone cannot become an `any`, since it does not say what type it is.
Give it one first: `var none: int? = nil; var a: any = none;`.

Only a value converts to `any`, not a collection of them: a `list<int>` is not
a `list<any>`. A literal where a `list<any>`, a map of `any` or a tuple of
`any` is expected converts each part, so `[1, "two", true]` is a valid
`list<any>` and `(1, "a")` a valid `(any, any)`.

`as` applies only to an `any`, and its type cannot be `any`: an `any` used
where an `any` is expected stays as it is, so an `any` never holds another
`any`.

## Built-in functions

### General

| Function | Meaning |
| --- | --- |
| `println(s: string)` | Print a line |
| `debug(x: any)` | Print any value with its type, for debugging |
| `panic(message: string)` | Stop the program with a runtime error that shows `message`. Of a message longer than 4,096 bytes it shows the first 4,096 and says how many more there are |
| `int_to_string(n: int): string` | Decimal text of `n` |
| `bool_to_string(b: bool): string` | `"true"` or `"false"` |
| `abs(n: int): int`, `min(a: int, b: int): int`, `max(a: int, b: int): int` | |

`debug(x)` prints one line: the value, then `: ` and the type it has as an
`any`. `debug([1, 2])` prints `[1, 2]: list<int>`. The value is written
like this:

| Value | Written |
| --- | --- |
| `int`, `bool`, `()`, `nil` | `5`, `true`, `()`, `nil` |
| `string` | As a literal: `"a\"b"` |
| A `T?` that is not `nil` | Its value: `5` |
| Tuple | `(1, "a")` |
| List | `[1, 2]` |
| Map | `{ "ada": 36, "alan": 41 }`, in increasing order of key; `{}` when empty |
| Struct | `Point { x: 1, y: -2 }`, in declaration order |
| Enum | `Shape.Circle(5)`, `Shape.Empty` |
| Ref | `ref#3`, or `ref#3 (empty)`; 3 is the ref's `id`, and its contents are not printed |
| An `any` inside the value | `any(1: int)` |
| `reflect::Type` | `type(list<Point>)` |
| `reflect::StructDef`, `reflect::EnumDef` | `Point` |

A `reflect::Type` that no type matches is written as the enum value it is:
`reflect::Type.Tuple([])`.

### Lists

| Function | Meaning |
| --- | --- |
| `xs[i]` | Element `i`, counting from 0; a runtime error when out of range |
| `len(xs: list<T>): int` | Number of elements |
| `append(xs: list<T>, x: T): list<T>` | A copy of `xs` with `x` added at the end |

`append` leaves `xs` as it was, so a call whose result is thrown away, as in
the statement `append(xs, 1);`, is an error: write `xs = append(xs, 1);`.

### Maps

| Function | Meaning |
| --- | --- |
| `m[k]` | The value for `k`; a runtime error when `k` is absent |
| `contains(m: map<K, V>, k: K): bool` | Whether `k` has a value |
| `len(m: map<K, V>): int` | Number of keys |
| `keys(m: map<K, V>): list<K>` | The keys, in increasing order |
| `entries(m: map<K, V>): list<(K, V)>` | The keys with their values, in increasing order of key |
| `remove(m: map<K, V>, k: K): map<K, V>` | A copy of `m` without `k` |

`false` comes before `true`, and strings are ordered by their bytes. When a
map literal gives the same key twice, the later entry wins.

`remove` leaves `m` as it was, so a call whose result is thrown away is an
error, as it is for `append`: write `m = remove(m, k);`.

### Strings

| Function | Meaning |
| --- | --- |
| `len(s: string): int` | Length in bytes |
| `a + b` | Concatenation |

Strings cannot be indexed.

## Streams

A serializer writes to an `io::Writer`; a deserializer reads from an
`io::Reader`. A stream is a sequence of items, each an `int` or a `string`.

| Function | Meaning |
| --- | --- |
| `io::write_int(w: io::Writer, n: int)` | Append an int |
| `io::write_string(w: io::Writer, s: string)` | Append a string |
| `io::read_int(r: io::Reader): int` | Take the next item, which must be an int |
| `io::read_string(r: io::Reader): string` | Take the next item, which must be a string |
| `io::at_end(r: io::Reader): bool` | Whether every item has been read |
| `io::writer(): io::Writer` | A new, empty writer, for testing |
| `io::reader(w: io::Writer): io::Reader` | A reader over everything written to `w` so far, for testing |

Reading an int where a string was written, or reading past the end, is a
runtime error that says which item it was. Writers and readers can be passed
to functions and kept in local variables, but not stored in a struct, tuple,
list, map, ref or `any`.

## Reflection

Reflection lets a function work on a value without knowing its type when it
is written. Everything for it lives in the `reflect::` namespace.

### Describing types

A `reflect::Type` describes a type. It is an ordinary enum, so a program takes
it apart with `match`:

```
type Type enum {
    Int,
    Bool,
    String,
    Unit,
    Any,
    Tuple(list<reflect::Type>),          // the part types, in order
    List(reflect::Type),                 // the element type
    Map((reflect::Type, reflect::Type)), // the key and value types
    Optional(reflect::Type),             // the type inside the ?
    Ref(reflect::Type),                  // the type the ref holds
    Struct(reflect::StructDef),          // a struct declaration
    Enum(reflect::EnumDef),              // an enum declaration
    StructDef,                           // the type reflect::StructDef
    EnumDef,                             // the type reflect::EnumDef
}
```

A struct or enum is described by its declaration, a `reflect::StructDef` or
`reflect::EnumDef`, rather than by its fields. A type can contain itself, like
`type Tree { children: list<Tree>; }`, and a description that spelled out
every field would never end. The functions below read a declaration's fields
or variants one level at a time, and find the type of a declaration by its
name.

| Function | Result |
| --- | --- |
| `type(T)` | The description of the type `T`, written in an expression: `type(list<Point>)` |
| `reflect::type_of(x: any): reflect::Type` | The type stored with `x` |
| `reflect::name(t)` | The type or declaration as written, such as `"list<Point>"` or `"Point"`; `t` is a `reflect::Type`, `reflect::StructDef` or `reflect::EnumDef` |
| `reflect::type_named(name: string): reflect::Type?` | The type of the struct or enum declared with `name`, or `nil` when there is none |
| `reflect::fields(d: reflect::StructDef): list<reflect::Field>` | The struct's fields, in declaration order |
| `reflect::variants(d: reflect::EnumDef): list<reflect::Variant>` | The enum's variants, in declaration order |

`reflect::Field` and `reflect::Variant` are structs:

```
type Field {
    name: string;
    ty: reflect::Type;
}

type Variant {
    name: string;
    payload: reflect::Type?;   // nil for a variant without a payload
}
```

Two descriptions are `==` when they describe the same type. Two declarations
are `==` when they are the same declaration.

The types in `reflect::` are described like any other: `type(reflect::Field)`
is a `reflect::Type.Struct`, `type(reflect::Type)` a `reflect::Type.Enum`,
and `type(reflect::StructDef)` is `reflect::Type.StructDef`. Streams have no
description: `type(io::Writer)` is an error.

`reflect::type_named` takes the name that `reflect::name` gives for a
declaration: for every struct or enum declaration `d`,
`reflect::type_named(reflect::name(d))` is the type of `d`. The three
declarations of `reflect::` are found as `"reflect::Field"`,
`"reflect::Variant"` and `"reflect::Type"`. Every other string gives `nil`,
the name of any other type included, such as `"int"` or `"list<Point>"`.

### Taking values apart

Each function takes an `any` and returns its parts as `any` values, each
stored with its declared type. The `any` must hold the right sort of value:
`reflect::get_field` on an `any` holding an `int` is a runtime error.

| For | Function | Result |
| --- | --- | --- |
| Struct | `reflect::get_field(x: any, name: string): any` | The field's value |
| Tuple | `reflect::tuple_items(x: any): list<any>` | The parts, in order |
| Enum | `reflect::variant_of(x: any): string` | The name of the variant |
| Enum | `reflect::payload(x: any): any` | The payload; a runtime error if the variant has none |
| List | `reflect::items(x: any): list<any>` | The elements, in order |
| Map | `reflect::entries(x: any): list<(any, any)>` | The keys with their values, in increasing order of key |
| Optional | `reflect::is_nil(x: any): bool` | Whether it is `nil` |
| Optional | `reflect::unwrap(x: any): any` | The value inside; a runtime error if `nil` |
| Ref | `reflect::deref(x: any): any` | The ref's current contents |
| Ref | `reflect::ref_id(x: any): int` | The same number `id` gives |

Ints, bools and strings come out with `as`: `x as int`.

### Building values

Each function takes what a `match` on the type's description gives: the
declaration for a struct or enum, and the inner types for the rest. It returns
an `any` holding a value of exactly the described type. A part of the wrong
type is a runtime error.

| For | Function | Result |
| --- | --- | --- |
| Struct | `reflect::make_struct(d: reflect::StructDef, values: list<any>): any` | A struct whose fields are `values`, in declaration order |
| Tuple | `reflect::make_tuple(parts: list<reflect::Type>, items: list<any>): any` | A tuple of `items` |
| Enum | `reflect::make_variant(d: reflect::EnumDef, name: string): any` | The variant `name`, which has no payload |
| Enum | `reflect::make_variant_with(d: reflect::EnumDef, name: string, payload: any): any` | The variant `name` carrying `payload` |
| List | `reflect::make_list(elem: reflect::Type, items: list<any>): any` | A `list<elem>` of `items` |
| Map | `reflect::make_map(key: reflect::Type, value: reflect::Type, entries: list<(any, any)>): any` | A `map<key, value>` of `entries`; when two have the same key, the later one wins |
| Optional | `reflect::make_nil(inner: reflect::Type): any` | `nil`, as an `inner?` |
| Optional | `reflect::make_some(inner: reflect::Type, x: any): any` | `x`, as an `inner?` |
| Ref | `reflect::make_ref(inner: reflect::Type): any` | A new, empty `ref<inner>` |
| Ref | `reflect::set_ref(r: any, x: any)` | Fill or replace the ref's contents |

For example, a list of `t`'s elements, rebuilt from parts:

```
match t {
    reflect::Type.List(elem) => reflect::make_list(elem, parts),
    _ => panic("not a list"),
}
```

An empty ref is the one value that `ref(...)` cannot make. It exists so that a
ref can be created before the value it will hold, which a cycle needs. It
stays empty until `set` or `reflect::set_ref` fills it, and reading it before
that, with `get` or `reflect::deref`, is a runtime error.

An entry of a map is a tuple of two `any` values, the key and its value.
`reflect::entries` returns a list of entries, and `reflect::make_map` takes
one, with the two types that `reflect::Type.Map((key, value))` gives: start
the list with `var pairs: list<(any, any)> = [];` and add each entry with
`pairs = append(pairs, (k, v));`.

A program may build `reflect::Type`, `reflect::Field` and `reflect::Variant`
values itself, as with any enum or struct. A description that no type
matches, such as `reflect::Type.Tuple([])` or a `Map` whose key type is not
`int`, `bool` or `string`, is a runtime error when it is used to build a
value. So is a key type given to `reflect::make_map` that is not one of
those three.

## Runtime errors and limits

A runtime error stops the program and reports the error, the line it happened
on and the chain of calls that led there. The errors are:

- integer overflow, or division or remainder by zero
- an index out of range, or a map key that is absent
- `!` on `nil`
- `as` on an `any` that holds a different type
- reading an empty ref
- a reflection function given a value of the wrong sort, or parts of the
  wrong type
- reading an int where a string was written or the other way round, or
  reading past the end of a stream
- a call to `panic`
- exceeding the step limit, the memory limit, the call-depth limit or the
  output limit

Every program runs under these four limits. None of them depends on the
machine or on the time of day: the same program on the same input uses the
same number of steps and the same amount of memory every time. The problem
statement gives the numbers. `prism run` allows 100,000,000 steps,
1,073,741,824 bytes of memory (1 GiB), calls 10,000 deep and 16,777,216 bytes
of output (16 MiB); its options `--steps`, `--memory` and `--call-depth`
change the first three, and `--stats` reports the steps a run used and its
peak memory.

### Steps

The **step limit** bounds the work a program may do. Each of these costs one
step:

| What | Each of these is one step |
| --- | --- |
| Operators | `+` `-` `*` `/` `%`, `<` `<=` `>` `>=`, `==` `!=`, `and` `or`, `??`, prefix `-` and `!`, `as` |
| Accesses | `.field`, `.0`, `xs[i]`, `m[k]`, postfix `!` |
| Updates | One `:=`, however long its path |
| Calls | A call of a function, `main` included, or of a built-in function, `ref(v)` included. `type(T)` is not a call and costs no step |
| Loops | Each turn of a `while`, and each element a `for` takes |

Some operations cost extra steps on top of their one, because the work they
do grows with their input:

| What | Extra steps |
| --- | --- |
| `==`, `!=` | One for each pair of values compared, the two operands themselves included: 1 for two ints, 11 for two equal lists of 10 ints. Comparing stops at the first difference |
| Work on a string | One per 16 bytes, rounded down: the result of `+`; the line `println` prints; the string `io::write_string` writes; what `panic` shows of its message; two strings of the same length compared by `==` or by a string pattern of a `match`; the name given to `reflect::get_field`, `reflect::make_variant`, `reflect::make_variant_with` or `reflect::type_named` |
| A map with string keys | For each key that `m[k]`, `m[k] := v`, `contains`, `remove`, a map literal or `reflect::make_map` compares with another: one per 16 bytes of the shorter of the two |
| A built-in that returns a list | One per element: `keys`, `entries`, `reflect::items`, `reflect::tuple_items`, `reflect::entries`, `reflect::fields`, `reflect::variants` |
| A built-in that takes a list of values | One per element of the list: `reflect::make_struct`, `reflect::make_tuple`, `reflect::make_list`, `reflect::make_map` |
| `debug` | One for each value it writes, one for each type in the type it writes, and one per 16 bytes of the line |
| `reflect::name` of a type | One for each type in the name, and one per 16 bytes of the name |
| A type description given to `reflect::make_tuple`, `make_list`, `make_map`, `make_nil`, `make_some` or `make_ref` | One, when the description came from `type(T)`, from `reflect::type_of`, from `reflect::type_named` or from a `match` on such a description. A description that the program put together itself, such as `reflect::Type.List(t)`, is looked through each time it is used, at one step for each part looked at; a part that came from `type(T)` or the like is one step and is not looked into |
| A type that is new | One for each type directly inside it, and at least one, the first time reflection builds a value of a type that the program has not met: one that it neither puts into an `any`, nor names in `type(T)` or `as T`, nor gives to a field or a payload, and that is not a part of such a type. The first time `reflect::type_named` finds a struct or an enum that the program has not met in any of these ways, it costs this one step too |

Everything else is **light work**: it is counted in units, and every 32 units
cost one step. One unit is:

- each small action that is not a step: reading a variable, a literal, a
  `type(T)`, an assignment to a variable, dropping the value of an
  expression, a jump inside an `if`, a `match` or a loop, a return;
- each variable that lets go of its value where its block ends, as the
  Memory section below describes; a variable whose type takes no memory
  beyond its slot, such as an `int` or a `bool`, costs nothing there;
- each parameter and local variable of a function, every time it is called;
  the names a pattern binds are local variables, and a `for` loop takes two
  more;
- each value put into a tuple, struct, enum value, `any` or ref that is being
  built, and 8 more for the value built: `(a, b)` is 10 units, and so is the
  copy of it that `:=` makes to replace one part;
- a list or a map that is being built: 8 for an empty one, and for one of up
  to 32 elements 16, plus 1 for each element of a list or 2 for each entry of
  a map. A longer one comes to about 1.3 for each element or 2.3 for each
  entry;
- each key that a map literal, `reflect::make_map`, a lookup, an update or a
  removal compares with another: 1 for an `int` or a `bool`, 12 for a string.
  A map literal or a `reflect::make_map` of 32 entries compares up to 129
  keys, and one of 100 entries about 600;
- what `append`, `:=` and `remove` copy of a list or a map, which is a small
  part of a large one: the figures follow;
- each part of a pattern, and each name and each group of names on the left
  side of an assignment from a tuple, the whole left side being one group:
  `a, b = t` is 3 units and `(a, b), c = t` is 5.

So no line of a program is free, but only loops and calls that do a great deal
of light work notice it. In steps of light work, on top of the one step that
each of these costs:

| What | Light work |
| --- | --- |
| `append(xs, x)` | A little over 1 step on average, however long the list is |
| `xs[i] := v` | A step and a quarter for each factor of 32 in the length of the list: 3 steps for 1,000 elements, 5 for a million |
| `m[k] := v`, `remove(m, k)` | 1 step for a map of 10 entries, 4 for 1,000, 7 for 100,000, 8 for a million |
| `m[k]`, `contains(m, k)` | One unit for each key compared, which is one for each doubling of the map's size: 10 units for 1,000 entries, 20 for a million |
| Any of these four on a map with string keys | The keys compared count 12 units each, not 1: 3 steps more for 1,000 entries, 7 more for a million |

For example, this program costs 11 steps:

```
fn main() {
    var i = 0;
    while i < 3 {
        i = i + 1;
    }
}
```

The call of `main` is 1, the four times `i < 3` is evaluated are 4, the three
turns of the loop are 3 and the three additions are 3. Its light work comes
to 29 units, which is short of a step: 1 for the variable `i` when `main` is
called, 2 for `var i = 0`, 7 for each turn, 3 for the last `i < 3` and 2 to
return.

### Memory

The **memory limit** bounds how much data a program holds at one time. Only
data the program can still reach counts. A value that no variable, no other
reachable value and no stream leads to any more is freed, and a program may
create and drop any amount of such garbage. Sizes come from this table, not
from the machine:

| Data | Counted bytes |
| --- | --- |
| A slot: a variable, a parameter, a field, an element, a value an expression is still working with | 16 |
| An `int`, a `bool`, `()`, `nil`, an enum value without a payload | Nothing beyond the slot it is in |
| A string | 32, plus its length rounded up to a multiple of 16, and at least 16: 48 for a string of up to 16 bytes, 144 for one of 100 bytes |
| A tuple or a struct | 32, plus 16 for each part or field |
| An enum value with a payload, an `any`, a ref | 48 |
| A list | 32, plus about 17.3 for each element. A short list takes a little more for each: a list of one element is 80 |
| A map | 32, plus about 34 to 36 for each entry. A small map takes more for each: a map of one entry is 96 |
| A call that has not returned | 32, plus 16 for each of its parameters and local variables. The names a pattern binds are local variables, and each `for` loop in the function adds two more |
| An `io::Writer` or an `io::Reader` | 32, plus 16 for each item written. A stream and its items are never freed |
| A type that is new, as in the steps table | 176 for a list, optional, ref, struct or enum type; 240 for a map type; 240, plus about 32 for each part, for a tuple type. A type is never freed |

A value in a slot counts for itself and for the slot: a list of three
structs of two `int`s each is the list and three structs. A `T?` that is not
`nil` takes what its `T` takes. A value that is reached in several ways is
counted once, so a string held by a thousand variables is one string and a
thousand slots. The program's own declarations and string literals count
from the start: a program that declares nothing begins at about 3,000 bytes.

A variable holds its value until its block ends, and no longer. The value
of a variable declared in the block of an `if`, in a `match` arm or in the
body of a loop stops counting, unless something else still reaches it, when
that block ends, at the end of each turn for a loop's body, or when a
`break`, a `continue` or a `return` leaves the block. The name a `for` loop
binds holds each element until the next one replaces it, and the last one
until the loop ends, which is also when the loop lets go of its list. A
variable of a function's outermost block and a parameter hold their values
until the function returns. Assigning to a variable lets go of the value it
held.

The interpreter does not measure after every operation. It measures from
time to time, each time after freeing what the program can no longer reach,
and once more when the program has finished. A measurement over the limit is
a runtime error at the line the program had reached. A program can allocate
at most half the limit between two measurements, so it is never over by more
than that without being stopped. Apart from the measurements, an operation
fails as soon as the memory in use, values not yet freed included, would pass
twice the limit; this stops a single call such as `entries(m)` from building
a value of any size.

The peak memory that `prism run --stats` reports is the largest measurement,
which is not the most the program ever held. Between two measurements a
program may hold up to twice what the first of them found, or a megabyte
more than it when that is larger, and let go of it again before the second.
The last measurement is taken after `main` has returned and its variables
are gone, so a program whose values and garbage never come to about a
megabyte, and so is not measured in between, reports little more than what
it began with.

When the measurements fall depends on the limit, since a program allocates
at most half of it between two of them. So a program that at some moment
holds more than its limit, but no more than one and a half times it, is
stopped only if a measurement falls on that moment: it may pass under one
limit and fail under a larger one. Under one limit a program always ends the
same way. A program that never holds more than its limit is never stopped,
and one that holds more than one and a half times its limit always is.

### Call depth and output

The **call-depth limit** bounds how many calls may be unfinished at once,
counting `main`. Calls in progress also count as memory, as the table above
shows.

The **output limit** bounds how many bytes `println` and `debug` may print,
line breaks included. A line that would pass the limit is not printed.
