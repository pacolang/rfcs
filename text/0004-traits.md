# RFC 0004: Traits

| | |
|---|---|
| **Status** | Accepted |
| **Authors** | Paco Core Team |
| **Created** | 2026-09-26 |

## Summary

A trait names a set of functions, constants and associated types. A type satisfies a trait implicitly, by having members with matching signatures. A trait with type parameters, or with no required method, is satisfied by a qualified block, `methods T: Trait<Args> { ... }`. Generic code states what it needs with bounds (`T: Ord + Copy`, or a `where` clause), is type-checked once against those bounds, and is checked again at each instantiation, with an error at the call site when a concrete type does not satisfy them. Operators and indexing resolve to a fixed set of operator traits, so a user type gets `+` or `m[i, j]` by providing the matching method. Calls through bounds are dispatched statically. A trait object, `dyn Trait` behind `&`, `&mut`, `Box`, `Rc` or `Arc`, is dispatched through a table.

## Motivation

Reusable code needs to say what it requires of a type: a `max` needs ordering, a hash map needs hashing and equality, a numeric kernel needs arithmetic. Without a way to state and check those requirements, generic code either cannot call anything on its type parameters or fails only after substitution, with errors deep inside library code.

User types also need to take part in the language's own syntax. A vector type should support `+`, a matrix should support `m[i, j]`, and an iterator should work in a `for` loop, all checked before the program runs and without runtime dispatch.

Finally, requiring every type to declare each trait it satisfies couples the type's author to every trait that might describe it. A type defined in one library cannot satisfy a trait defined later in another without one of them changing.

## Guide-level explanation

### Declaring a trait

A trait lists required methods, which end in `;`, and may give default bodies:

```paco
trait Shape {
    fn area(&self) -> i64;
    fn is_empty(&self) -> bool { self.area() == 0 }
}
```

### Satisfying a trait

A type satisfies `Shape` by having an `area` method with the same signature. Nothing else is written:

```paco
struct Square {
    side: i64,

    fn area(&self) -> i64 { self.side * self.side }
}
```

`Square` does not define `is_empty`, so it gets the trait's default.

### Satisfying a trait with a block

A type can convert from several error types, or be indexed in several ways, so a trait with type parameters needs one implementation for each set of arguments. A qualified block ([RFC 0003](0003-methods.md)) names the trait:

```paco
methods AppError: From<IoError> {
    fn from(e: IoError) -> AppError { AppError::Io(e) }
}

methods AppError: From<ParseError> {
    fn from(e: ParseError) -> AppError { AppError::Parse(e) }
}
```

The same form satisfies two traits whose method names collide, satisfies a trait of yours for a type from another module, and marks a type with a trait that requires nothing: `methods Token: Secret {}`.

### Bounds

A generic parameter lists the traits it requires. Inside the body, only what those traits provide may be used:

```paco
fn total<T: Shape>(x: &T) -> i64 { x.area() }

fn largest<T>(a: T, b: T) -> T where T: Ord + Copy {
    if a > b { a } else { b }
}
```

`T: A + B` and `where T: A + B` mean the same thing. Bounds may appear on functions, structs, enums, traits and `methods` blocks.

Calling a method no bound provides is an error at the definition:

```paco
fn f<T: Shape>(x: &T) -> i64 { x.perimeter() }
// ERROR: `perimeter` is not provided by the bounds of `T` (`Shape`)
```

Using a generic item with a type that does not satisfy its bounds is an error at the use site:

```paco
struct Circle { r: i64 }

total(&Circle { r: 1 });
// ERROR: `Circle` does not satisfy `Shape`: missing method `area`
```

If `Circle` had `fn area(&self) -> f64`, the error would report a signature mismatch and show both signatures.

### Associated types

A trait can leave a type for the implementing type to choose:

```paco
trait Index<Idx> {
    type Output;
    fn index(&self, i: Idx) -> &Self::Output;
}
```

The implementing type supplies it with a `type` member, in its own block or in the qualified block:

```paco
pub struct Matrix {
    data: []f32,
    cols: i64,
}

methods Matrix: Index<(i64, i64)> {
    type Output = f32;

    fn index(&self, i: (i64, i64)) -> &f32 {
        let (row, col) = i;
        &self.data[row * self.cols + col]
    }
}
```

When exactly one required method of the trait mentions the associated type, the compiler can read it from that method's signature, and the `type` member may be left out. An iterator whose `next` returns `Option<i64>` has `Item = i64`:

```paco
struct Countdown {
    n: i64,

    fn next(&mut self) -> Option<i64> {
        if self.n == 0 { None } else { self.n = self.n - 1; Some(self.n) }
    }
}
```

Generic code refers to the chosen type through the parameter, as `I::Item`. A bound can also fix it: `I: Iter<Item = i64>` accepts only iterators of `i64`.

### Operators

Operators are calls to methods of operator traits in the prelude ([RFC 0013](0013-prelude.md)):

| Syntax | Trait | Method |
|---|---|---|
| `a + b`, `a - b`, `a * b`, `a / b`, `a % b` | `Add`, `Sub`, `Mul`, `Div`, `Rem` | `fn add(&self, other: Self) -> Self`, ... |
| `-a` | `Neg` | `fn neg(&self) -> Self` |
| `a == b`, `a != b` | `Eq` | `fn eq(&self, other: &Self) -> bool` |
| `a < b`, `a <= b`, `a > b`, `a >= b` | `Ord` | `fn cmp(&self, other: &Self) -> i64` |
| `a[i]`, `a[i, j]`, ... | `Index<Idx>` | `fn index(&self, i: Idx) -> &Self::Output` |
| `a[i] = v` | `IndexMut<Idx>` | `fn index_mut(&mut self, i: Idx) -> &mut Self::Output` |
| `for x in it` | `Iter` | `fn next(&mut self) -> Option<Self::Item>` |
| `f(...)` on a value | `Call` | `call` |

A type with an `add` method of the right shape supports `+`:

```paco
struct Vec2 {
    x: f64,
    y: f64,

    fn add(&self, other: Self) -> Self { Vec2 { x: self.x + other.x, y: self.y + other.y } }
}

let v = v1 + v2;   // Vec2::add(&v1, v2)
```

`value(args)` on a value that is not a function is `value.call(args)`. The method takes any parameters and any receiver; the trait `Call` describes the one with the form `call(&self)`, so `F: Call` enables `f()`. The value is not of a function type and cannot be passed where an `fn` is expected.

A bound on an operator trait enables the operator in generic code: `fn sum<T: Add + Copy>(a: T, b: T) -> T { a + b }` works for `i64` and for `Vec2`.

Indexing takes one subscript or several. `a[i]` resolves through `Index<i64>`, `m[i, j]` through `Index<(i64, i64)>`, and `t[i, j, k]` through `Index<(i64, i64, i64)>`.

The primitive types satisfy the relevant traits natively: `1 + 2` and `a == b` work because the compiler knows the primitives' behavior, not because a library defines methods on them.

### Trait objects

When the concrete type is known only at run time, code names the trait itself, behind a pointer:

```paco
let mut shapes: Vec<Box<dyn Shape>> = Vec::new();
shapes.push(Box::new(Rect { w: 2, h: 4 }));
shapes.push(Box::new(Square { side: 2 }));
for s in &shapes { total += s.area() }
```

A pointer to a concrete type becomes a pointer to a trait object wherever one is expected. `dyn` in the type is the visible sign of the cost: a second word that points to a table of methods, and an indirect call.

## Reference-level explanation

### Trait declarations

```ebnf
TraitDecl        = "trait" Identifier [ GenericParams ] [ WhereClause ] "{" { TraitMember } "}" ;
TraitMember      = { OuterAttribute } ( TraitFunctionDecl | ConstDecl | AssocTypeDecl ) ;
AssocTypeDecl    = "type" Identifier [ ":" TraitBoundList ] [ "=" Type ] ";" ;
```

A trait function ending in `;` is required. One ending in a block is a default method. Member signatures are resolved with `Self`, the trait's generic parameters and projections such as `Self::Output` in scope; an unknown type in a member signature is reported at that type.

A struct, enum or qualified block binds an associated type with `type Name = Type;`. In a qualified block the binding belongs to that block's trait.

### Satisfaction

How a trait is satisfied depends on its kind. No trait is satisfied by default.

| Kind | Traits | Satisfied by |
|---|---|---|
| Property | `Copy`, `Numeric`, `Float` | a predicate the compiler computes over the type: `Copy` by the rules of [RFC 0001](0001-ownership-and-borrowing.md), `Numeric` and `Float` for the primitives only |
| Structural | traits without type parameters that have a required method | the type's inherent methods, or a qualified block |
| Generic | traits with type parameters | a qualified block |
| Marker | other traits with no required method | a qualified block, which may be empty |

A concrete type `C` satisfies a structural trait `Tr` when, after substituting `Self` with `C` and each associated type with its binding:

- `C` has an inherent method or associated function for every required member of `Tr`, with the same name, the same receiver kind (`&self`, `&mut self` or `self`, exactly), the same parameter types and the same return type;
- every associated type of `Tr` is bound, either by a `type` member or by inference.

Inherent methods come from `C`'s own block and from `methods` blocks without a trait in the module that defines `C`. Methods that another module adds never count, so whether a type satisfies a trait does not depend on what the current module imports. When `C` is `pub`, only its `pub` methods count; `drop` is the exception, since it is the destructor whatever its visibility. An associated type is inferred when it has no `type` member and exactly one required method mentions it; if inference is ambiguous, the compiler asks for an explicit `type` member.

Each distinct set of trait arguments is a distinct trait: satisfying `Index<i64>` says nothing about `Index<(i64, i64)>`, and `T: From<A>` and `T: From<B>` are different bounds.

A qualified block is written in the module of the type or of the trait. Two blocks whose types and trait arguments can be made equal by some substitution of their parameters are an error, as is a block for a trait the type already satisfies structurally or for a property. There is no specialization.

`Iter` has one more condition: the items must not borrow the iterator itself ([RFC 0001](0001-ownership-and-borrowing.md)).

### Native satisfaction by primitives

- Integer and float primitives satisfy `Add`, `Sub`, `Mul`, `Div`, `Rem`, `Eq`, `Ord`, `Clone`, `Copy`, `Display` and `Numeric`. Signed integers and floats also satisfy `Neg`.
- `bool` and `char` satisfy `Eq`, `Ord`, `Clone`, `Copy` and `Display`.
- `string` satisfies `Eq`, `Ord`, `Clone` and `Display`.
- `string` also satisfies `Add`.
- Every integer type, `bool`, `char` and `string` satisfy `Hash`. Floats do not.
- A tuple satisfies `Eq` when each of its elements does, and the same goes for `Hash` and `Clone`. Tuples compare element by element, left to right, stopping at the first difference.

### Reference types

Calling a method through a reference looks through it to the referent. Satisfying a bound does not: a reference type satisfies only the traits below, and a qualified block cannot name one.

| Trait | `&T` | `&mut T` |
|---|---|---|
| `Copy`, `Clone` | yes, copying the reference | no |
| `Display`, `Hash`, `Call` | when `T` does | when `T` does |
| `Eq`, `Ord` | when `T` does, comparing the referents | no |
| `Iter` | no | when `T` does, with the same `Item` |
| every other trait | no | no |

### Bounds

```ebnf
GenericParam   = Identifier [ ":" TraitBoundList ] | ... ;
WhereClause    = "where" WhereBound { "," WhereBound } [ "," ] ;
WhereBound     = ( Lifetime | Type ) ":" TraitBoundList ;
TraitBoundList = TraitBound { "+" TraitBound } ;
TraitBound     = [ "?" ] ( TraitRef | TypeBound ) ;
TraitRef       = Path | GenericType ;
TypeBound      = TypePath [ "<" AssocBinding { "," AssocBinding } ">" ] ;
AssocBinding   = Identifier "=" Type ;
```

A bound naming something that is not a trait is an error. A `?Trait` bound is rejected as not supported.

Inside a generic item, a method call, associated function call, operator or associated type projection (`T::Item`) on a bounded parameter resolves against the signatures of its bounding traits, including their default methods. Anything not provided by a bound is an error at that expression, naming the parameter and its bounds. The body is checked once, at its definition.

At each use of a generic item with concrete type arguments, each argument is checked against its bounds by the satisfaction rule. A failure is reported at the use site and names the type, the trait, and the missing member or the mismatched signatures.

### Default methods

A default method is available on every satisfying type that does not define a method of the same name. It is instantiated for each concrete type that uses it, with `Self` bound to that type. A type that defines the method uses its own.

### Dispatch

Generic items are instantiated per set of concrete type arguments. A call through a bound compiles to a direct call to the concrete type's method in each instance, with no table or runtime lookup.

### Trait objects

1. `&dyn Trait`, `&mut dyn Trait`, `Box<dyn Trait>`, `Rc<dyn Trait>` and `Arc<dyn Trait>` are types. `dyn Trait` anywhere else is an error, because its size is not known.
2. `&T`, `&mut T`, `Box<T>`, `Rc<T>` and `Arc<T>` coerce to the matching trait object at every place where a type is expected, when `T` is a concrete type that satisfies `Trait`. A slice does not coerce, because a borrow of it carries its length, which a call through the table does not pass. This is the only implicit conversion in the language.
3. A trait can be used as `dyn` when a table can hold each of its methods: a `&self` or `&mut self` receiver, no type parameters, and no `Self` outside the receiver. A trait with type parameters of its own cannot.
4. A `&mut self` method is called through `&mut dyn Trait` or a `mut` binding of a `Box<dyn Trait>`, never through `Rc` or `Arc`, which share their value.
5. `&Box<dyn Trait>` coerces to `&dyn Trait` and `&mut Box<dyn Trait>` to `&mut dyn Trait`. Cloning an `Rc<dyn Trait>` or `Arc<dyn Trait>` copies the pointer. An operation that needs the hidden value itself is an error: `Box::new` and `into_inner` with `T = dyn Trait`, reading or assigning `*b`, cloning the box, and passing or returning `dyn Trait` by value.
6. An owned trait object forgets the type it holds, so the coercion checks what later code cannot. The type holds no borrow, and for `Box<dyn Trait>` and `Arc<dyn Trait>` it may cross into another task ([RFC 0001](0001-ownership-and-borrowing.md)). `Box<dyn Trait>` and `Arc<dyn Trait>` may therefore always cross into a task, and `Rc<dyn Trait>` never does. When the type is a parameter of a generic function, each call is checked.
7. `&dyn Trait` and `&mut dyn Trait` put no condition on the concrete type and never cross into a task, not even one that a scope joins. An `Arc<dyn Trait>` is shared instead.
8. A `Box<T>` is one pointer to the value, with no header. A trait object is two words: the data pointer and the table. For `Rc` and `Arc` the first word is the counted block, as in `Rc<T>`.
9. The table starts with three slots, before the methods: `drop_in_place: fn(*mut u8)`, `size: i64` and `align: i64`.

### Operator resolution

A binary operator `a op b` is the call `a.method(b)` of the corresponding trait. The operands follow the method's parameters: the left operand is borrowed for a `&self` receiver; the right operand is moved when the parameter is `Self` by value and the type is not `Copy`, and borrowed when it is `&Self`. `a < b` and the other ordering operators evaluate `a.cmp(b)` against `0`. `!=` is the negation of `eq`. A unary `-a` is `a.neg()`.

An index expression with one subscript `a[e]` resolves through `Index<E>`, where `E` is the type of `e`. With several subscripts `a[e1, ..., en]` it resolves through `Index<(E1, ..., En)>`, with the subscripts passed as a tuple. The type of the index expression is the `Output` of that trait for the indexed type.

An assignment `a[e] = v` calls `index_mut` of `IndexMut<E>`, chosen the same way.

A `for` loop over a value calls its `Iter::next` until it returns `None`.

Operators bind to the prelude's operator traits, not to whatever those names resolve to in the current module. Shadowing `Add` in a module does not change what `+` means there ([RFC 0013](0013-prelude.md)).

The bitwise operators `&`, `|`, `^`, `<<`, `>>` and prefix `~` apply to integer types only and are not overloadable.

## Drawbacks

A type can satisfy a trait by coincidence, when it happens to have a method with the same name and signature. Matching whole signatures makes this rarer than matching names, but it cannot rule it out.

Because no declaration ties a type to a structural trait, renaming or changing a method can silently stop a type from satisfying a trait. The error appears where the type is used with a bounded generic, which may be far from the change.

Checking satisfaction at every instantiation, and generating code per instantiation, adds compile time and binary size in heavily generic programs.

The type of an index expression depends on trait resolution, so the checker must resolve `Index` before it can report a precise error for a malformed index.

## Rationale and alternatives

**Explicit declarations (`impl Trait for Type`, `implements`).** They document intent and prevent accidental satisfaction. They also require the type's author or the trait's author to write the link, and bring rules about where such declarations may live and how overlapping ones are resolved. Structural satisfaction lets independent libraries meet without either changing, and has no overlap to resolve. It works only when a type can satisfy a trait in one way. A trait with type parameters can be satisfied once per set of arguments, which one method name can't express, so those traits, and only those and markers, need a declaration.

**Counting methods added by any module in scope.** It would let an extension block satisfy a trait, but the same type would then satisfy a trait in one module and not in another, and two modules could disagree about which method it means. A block in the module of the type or of the trait has one answer everywhere.

**Marking what a trait object may hide in its type** (`Box<dyn Trait + Send>` and a lifetime, as in Rust). It lets one program own objects that borrow or that stay in one task. It also puts two more facts into every signature that names an object, usually to say the same thing. In Paco the pointer decides: `Box` and `Arc` hold what may cross into a task, `Rc` holds what may not, and only `&dyn` may hide a borrow.

**Matching by method name only.** Simpler, but a same-named method with different types would satisfy the trait and fail later. Matching the full signature, including the receiver kind, keeps satisfaction precise.

**Checking generic bodies only after substitution.** This needs no bounds at all, but errors appear inside library code for each bad instantiation. Checking the body against its bounds once gives errors at the definition, and checking instantiations gives errors at the call site.

**Runtime dispatch for operators and reflection.** Resolving `+` or indexing through runtime tables is flexible, but it moves type errors to runtime and adds a lookup to every operation. Operator traits resolve at compile time to a direct call.

**Tuple or method syntax for multidimensional indexing.** `a[(i, j)]` needs no new grammar but doubles the brackets in the code that uses indexing most. `a.at(i, j)` also needs no grammar change but is not how indexing is written in numeric code. `a[i, j]` needs one small grammar change and reads like the mathematics.

**Traits without associated types.** Without them, `Index`, `Iter` and similar traits cannot state their output type. Associated types let the implementing type choose it once, and let generic code name it as `T::Item`.

## Prior art

Go interfaces are satisfied structurally, without a declaration, and checked statically. Rust traits provide bounds, `where` clauses, default methods and associated types, with explicit `impl` declarations. Swift protocols have associated types. C++ templates check after substitution; C++ concepts add checked requirements. Haskell type classes are the origin of bounded polymorphism with explicit instances. NumPy, Julia and Fortran write multidimensional indexing as `a[i, j]`.

## Unresolved questions

- How constant members of a trait take part in satisfaction.

## Future possibilities

- Trait objects of traits with type parameters, and of more than one trait (`dyn A + B`).

## Changes

- 2026-12-30, [pacolang/paco#274](https://github.com/pacolang/paco/issues/274): traits with type parameters and marker traits are satisfied by a qualified block; only methods from the type's own module count; adds `IndexMut`, associated type bindings in bounds and the table of traits a reference satisfies.
- 2026-12-30, [pacolang/paco#272](https://github.com/pacolang/paco/issues/272): adds trait objects, borrowed (`&dyn Trait`, `&mut dyn Trait`) and owned (`Box<dyn Trait>`, `Rc<dyn Trait>`, `Arc<dyn Trait>`).
- 2026-12-30, [pacolang/paco#388](https://github.com/pacolang/paco/issues/388): a tuple satisfies `Eq` and `Hash` when its elements do.
- 2026-12-30, [pacolang/paco#392](https://github.com/pacolang/paco/issues/392): a tuple satisfies `Clone` when its elements do.
- 2026-12-30, [pacolang/paco#477](https://github.com/pacolang/paco/issues/477): says what calling a value that is not a function does, and that its `call` method takes any parameters.
