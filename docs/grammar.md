# Prism grammar

This is the complete syntax of Prism, in EBNF. The [language reference](language.md)
explains what each construct means.

Notation: `'x'` is a literal token, `x?` is optional, `x*` is zero or more,
`( ... )` groups, and `|` separates alternatives.

## Programs and declarations

```ebnf
program     ::= item* EOF

item        ::= struct_decl | enum_decl | fn_decl

struct_decl ::= 'type' IDENT '{' ( field_decl ( ';' field_decl )* ';'? )? '}' ';'?
field_decl  ::= IDENT ':' type

enum_decl   ::= 'type' IDENT 'enum' '{' ( variant ( ',' variant )* ','? )? '}' ';'?
variant     ::= IDENT ( '(' type ')' )?

fn_decl     ::= 'fn' IDENT '(' params? ')' ( ':' type )? block
params      ::= param ( ',' param )* ','?
param       ::= IDENT ':' type
```

## Types

```ebnf
type        ::= base_type '?'?

base_type   ::= 'int' | 'bool' | 'string' | 'any'
              | 'list' '<' type '>'
              | 'map' '<' type ',' type '>'
              | 'ref' '<' type '>'
              | '(' ')'
              | '(' type ',' type ( ',' type )* ','? ')'
              | path

path        ::= IDENT ( '::' IDENT )*
```

`T??` is not a type: an optional cannot be made optional again. There are no
one-part tuples, and `(T)` is not a type.

## Blocks and statements

```ebnf
block       ::= '{' block_item* '}'
block_item  ::= stmt | block ';'? | expr ';'?

stmt        ::= assignment ';'?
              | 'while' cond block
              | 'for' pattern 'in' cond block

if_expr     ::= 'if' cond block ( 'else' ( if_expr | block ) )?

match_expr  ::= 'match' cond '{' ( arm ( ',' arm )* ','? )? '}'
arm         ::= pattern '=>' ( block | expr )

cond        ::= expr

assignment  ::= target ( ':' type )? '=' expr
target      ::= target_item ( ',' target_item )* ','?
target_item ::= 'var' IDENT
              | IDENT
              | '_'
              | '(' target ')'
```

Notes:

- A `cond` is an ordinary expression, except that a struct literal or map
  literal at its top level must be wrapped in parentheses. Without the rule,
  `if p == Point { ... }` could not tell the literal's `{` from the body's.
- When a block's last item is an expression with no `;` after it, that
  expression is the block's value. A block written as an item counts as an
  expression here, like `if` and `match`.
- An item that starts with `{`, `if` or `match` ends at its closing `}`, so
  `if a { f() } -x` is two items, not a subtraction.
- Any other expression is read as far as it can go, across line breaks. A
  line that starts with `-`, `(` or `[` continues the expression on the line
  before; a `;` ends it.
- A `{` at the start of an item always opens a block, never a map literal.
- In an assignment, `var x` declares a new variable, a bare `x` assigns an
  existing local variable or parameter, and `_` discards a value. A target
  with more than one item, or one in parentheses, unpacks a tuple. Each item
  says for itself whether it is new, so `var a, b = pair;` declares `a` and
  assigns the existing `b`.
- The type after the target, if any, is the type of the whole right side.
- A statement is an assignment when a `=` follows a well-formed target at its
  top level; otherwise it is an expression. `f(x);` is an expression and
  `a, b = (b, a);` an assignment.
- Fields, tuple parts, list elements and map entries cannot be assigned with
  `=`. They are changed with `:=`, which builds a new value.
- The pattern of a `for` cannot fail: it uses only names, `_` and tuple
  patterns.
- A program may nest at most 256 levels deep. Brackets, blocks, prefix
  operators and `else if` each open a level, and so does each operator in a
  chain such as `a + b + c` or `x.f.g`. Deeper nesting is a syntax error.

## Patterns

```ebnf
pattern     ::= '_'
              | IDENT
              | literal
              | '(' ')'
              | '(' pattern ',' pattern ( ',' pattern )* ','? ')'
              | path '.' IDENT ( '(' pattern ')' )?

literal     ::= '-'? INT | STRING | 'true' | 'false' | 'nil'
```

A bare `IDENT` always binds a new name. A variant is always written with its
enum's name, as in `Shape.Circle(r)`, so the two cannot be confused.

## Expressions

From lowest precedence to highest:

```ebnf
expr        ::= jump
              | update

jump        ::= 'return' expr?
              | 'break'
              | 'continue'

update      ::= coalesce ( ':=' expr | '??' jump )?

coalesce    ::= or_expr ( '??' or_expr )*
or_expr     ::= and_expr ( 'or' and_expr )*
and_expr    ::= compare ( 'and' compare )*
compare     ::= additive ( ( '==' | '!=' | '<' | '<=' | '>' | '>=' ) additive )?
additive    ::= multiplicative ( ( '+' | '-' ) multiplicative )*
multiplicative ::= cast ( ( '*' | '/' | '%' ) cast )*
cast        ::= unary ( 'as' type )*
unary       ::= ( '!' | '-' ) unary | postfix

postfix     ::= primary postfix_op*
postfix_op  ::= '.' IDENT
              | '.' INT
              | '[' expr ']'
              | '!'
              | '(' args? ')'

primary     ::= INT
              | '-' INT
              | STRING
              | 'true' | 'false' | 'nil'
              | path
              | struct_lit
              | list_lit
              | map_lit
              | tuple_lit
              | if_expr
              | match_expr
              | 'ref' '(' expr ')'
              | 'type' '(' type ')'
              | '(' expr ')'

args        ::= expr ( ',' expr )* ','?

struct_lit  ::= path '{' ( field_init ( ',' field_init )* ','? )? '}'
field_init  ::= IDENT ':' expr

list_lit    ::= '[' args? ']'
map_lit     ::= '{' ( entry ( ',' entry )* ','? )? '}'
entry       ::= expr ':' expr
tuple_lit   ::= '(' ')'
              | '(' expr ',' expr ( ',' expr )* ','? ')'
```

Notes:

- The left side of `:=` must be a variable followed by at least one field
  access, tuple part or index, such as `p.x`, `pair.1`, `xs[0]` or
  `poly.points[2].y`. It is right-associative.
- `return`, `break` and `continue` produce no value and fit wherever any type
  is expected. `return` takes the expression after it when there is one, even
  on the next line.
- One of the three can be the last fallback of a `??` without parentheses:
  `o ?? return nil`. It is the fallback for everything before it, so
  `a ?? b ?? break` is `(a ?? b) ?? break`, and a `return` there takes the
  rest of the expression like any other, so `a ?? return b ?? c` returns
  `b ?? c`. After any other operator a jump needs parentheses, as in
  `a or (return)`.
- The `'-' INT` of `primary` is only the smallest `int`,
  `-9223372036854775808`, which is one literal. Before any other number a
  `-` is the operator of `unary`.
- Only functions and enum variants can be called. `Shape.Circle(5)` is a
  variant with its payload; `Shape.Empty` is a variant without one.
- Comparisons do not chain: `a < b < c` is a syntax error.
- The postfix `!` unwraps an optional. The prefix `!` negates a `bool`.
- `x as int? ?? 0` needs the space between `?` and `??`, since `int??` reads
  as `int` followed by `??`.

## Tokens

```ebnf
IDENT       ::= ( letter | '_' ) ( letter | digit | '_' )*
INT         ::= digit+
STRING      ::= '"' ( char | escape )* '"'
escape      ::= '\\' ( '"' | '\\' | 'n' | 't' )
letter      ::= 'A' ... 'Z' | 'a' ... 'z'
digit       ::= '0' ... '9'
```

A `char` is any character other than `"` and `\`, line breaks included, so a
string can span lines. A `\` followed by anything but `"`, `\`, `n` or `t` is
an error. Letters and digits are ASCII only.

An `INT` is at most 9223372036854775807, the largest `int`. Negative numbers
are written with the unary `-`. The smallest `int` is one further from zero
than the largest, so the digits `9223372036854775808` are allowed in one
place: right after a `-` that would otherwise negate them, in an expression
or in a literal pattern. `-9223372036854775808` is then one literal, with or
without space after the `-`. Anywhere else those digits are no `int` and an
error, as in `-(9223372036854775808)`, or in `1 -9223372036854775808`, where
the `-` subtracts. After the `.` of a tuple part they are a part number like
any other, of a part that no tuple has.

There are no floating-point numbers, so `t.0.1` is the part `1` of the part
`0` of `t`.

Comments run from `//` to the end of the line. Whitespace separates tokens and
has no other meaning.

Keywords, which cannot be used as identifiers:

```text
and  any  as  bool  break  continue  else  enum  false  fn  for  if  in
int  list  map  match  nil  or  ref  return  string  true  type  var  while
```
