# The Prism language

Prism is a small, statically typed language. If you know Java, Rust or Go,
most of it will look familiar. The exact syntax is in the [grammar](grammar.md), and [`examples/`](../examples)
has complete programs.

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
| `int` | 64-bit signed integers | Overflow is a runtime error |
| `bool` | `true`, `false` | |
| `string` | Text | |
| `()` | The single value `()` | The default return type of a function |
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
functions are not values. For instance, `var len = len(xs);` is allowed.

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
its payload. If you need more than one, use a tuple or a struct to carry more.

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
never reach its end. A `;` after its last expression throws the value away.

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

A `match` must cover every value its input could have.
An arm that can never be reached, because the arms above it already
cover every value it fits, is also an error.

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
| `==` `!=` `<` `<=` `>` `>=` | Comparison |
| `+` `-` | Addition, subtraction, string concatenation |
| `*` `/` `%` | Multiplication, division, remainder |
| `as` | Checked conversion out of `any` |
| `!` `-` (prefix) | Logical not, negation |
| `.f` `.0` `[i]` `!` `(...)` (postfix) | Field, tuple part, index, unwrap, call |

Operands, arguments and the parts of a literal are evaluated left to right,
as written.

`/` rounds toward zero and `%` takes the sign of its left side. Dividing by
zero is a runtime error.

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

`!` and `??` work only on optionals.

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
