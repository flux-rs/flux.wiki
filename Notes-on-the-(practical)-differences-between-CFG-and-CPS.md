# A comparison between CFG and CPS
This is an example with a simple control flow to demonstrate some practical differences between CFG and CPS.

```rust
#[liquid::ty("fn(n: i32) -> {v: i32 | v >= 0}"]
fn abs(mut n: i32) -> i32 {
    if n < 0 {
        n = -n;
    }
    n
}
```

## CFG

This is the textual representation of the corresponding mir program produced by rustc. I added annotations on top of each basic block.
Their meaning is not relevant to understand the differences between CFG and CPS. The important bit is that they
should be read as preconditions that need to be satisfied before *jumping* into the basic block (in the form of subtyping).
Important things to mention are (1) the *locals* (program variables in mir lingo) at the top are in scope for the entire
body of the functions and (2) `switchInt` (generalized `if`) is a terminator, i.e., it immediately
jumps to a continuation after testing the discriminant.

```rust
fn abs(_1: i32) -> {i32 | v >= 0} {
    let mut _0: i32;
    let mut _2: bool;
    let mut _3: i32;
    let mut _4: i32;

    // [g2: uninit(1), g3: {int | _ }, g4: uninit(1), g5: uninit(1), g6: uninit(1)]
    // [_0: own(g2)  , _1: own(g3)   , _2: own(g4)  , _3: own(g5)  , _4: own(g6)]
    bb0: {
        _3 = _1;
        _2 = Lt(move _3, const 0_i32);
        switchInt(_2) -> [false: bb1, otherwise: bb2];
    }

    // [g7: uninit(1), g8: {int | _ }, g9: uninit(1), g10: uninit(1), g11: uninit(1)]
    // [_0: own(g7)  , _1: own(g8)   , _2: own(g9)  , _3: own(g10)  , _4: own(g11)]
    bb1: {
        goto -> bb3;
    }

    // [g12: uninit(1), g13: {int | _ }, g14: uninit(1), g15: uninit(1), g16: uninit(1)]
    // [_0: own(g12) , _1: own(g13)   , _2: own(g14)  , _3: own(g15)  , _4: own(g16)]
    bb2: {
        _4 = _1;
        _1 = Neg(move _4);
        goto -> bb3;
    }

    // [g17: uninit(1), g18: {int | _ }, g19: uninit(1), g20: uninit(1), g21: uninit(1)]
    // [_0: own(g17) , _1: own(g18)   , _2: own(g19)  , _3: own(g20)  , _4: own(g21)]
    bb3: {
        _0 = _1; 
        return;
    }
}
```

## CPS - Take 1

This is the naive translation into CPS from the CFG. Not surprisingly it looks almost identical to the CFG but with fancier syntax.
Differences are:
* Let bindings declare a lexical scope. This program doesn't take advantage and all locals are declared at the top level.
* It uses the (more functional) syntax `case of` instead of `switchInt` which can contain extra statements in each branch and does not
need to jump right away to another continuation. This program doesn't take advantage of this.
* `letcont` also declares a lexical scope but this program doesn't exploit it as all continuation are declared to be mutually recursive at the top level.

```rust
fn abs(g0: int; _1: own(g0)) -> {int | V >= 0} ret k6(g1: int; own(g1)) =
  let _0 = alloc(1) in
  let _2 = alloc(1) in
  let _3 = alloc(1) in
  let _4 = alloc(1) in

  letcont k0( g2: uninit(1), g3: {int | _ }, g4: uninit(1), g5: uninit(1), g6: uninit(1)
            ; _0: own(g2)  , _1: own(g3)   , _2: own(g4)  , _3: own(g5)  , _4: own(g6)
            ) =
    _3 := _1;
    _2 := Lt(move _3, 0);
    case _2 of
      false => jump k1()
      true  => jump k2()
  and k1( g7: uninit(1), g8: {int | _ }, g9: uninit(1), g10: uninit(1), g11: uninit(1)
        ; _0: own(g7)  , _1: own(g8)   , _2: own(g9)  , _3: own(g10)  , _4: own(g11)
        ) =
    jump k3()
  and k2( g12: uninit(1), g13: {int | _ }, g14: uninit(1), g15: uninit(1), g16: uninit(1)
        ;  _0: own(g12) , _1: own(g13)   , _2: own(g14)  , _3: own(g15)  , _4: own(g16)
        ) =
    _4 = _1;
    _1 = Neg(move _4);
    jump k3()
  and k3( g17: uninit(1), g18: {int | _ }, g19: uninit(1), g20: uninit(1), g21: uninit(1)
        ;  _0: own(g17) , _1: own(g18)   , _2: own(g19)  , _3: own(g20)  , _4: own(g21)
        ) =
    _0 = _1;
    jump k4(_0)
  in
  jump k0()
```

## CPS - Take 2

One thing to note is that continuations `k1` and `k2` are redundant and can be "inlined" in the branches of the `case of` resulting
in the following program which needs to check for fewer jumps and hence it generates a smaller VC. This observation is equivalent to the fact that in the CFG one only needs to check jumping to a continuation at join points, i.e., nodes with more than one
incoming edge. To generate this optimized CPS program from the CFG one would need to look at the dominator tree, which can, in turn, be
used to implement the same optimization directly in the CFG. In a way, when translating to CPS one pays the price by making the
translation smarter and keeping the checker "simpler" while doing the checking directly in the CFG requires making the checker smarter.

```rust
fn abs(g0: int; _1: own(g0)) -> {int | V >= 0} ret k6(g1: int; own(g1)) =
  let _0 = alloc(1) in
  let _2 = alloc(1) in
  let _3 = alloc(1) in
  let _4 = alloc(1) in

  letcont k0( g2: uninit(1), g3: {int | _ }, g4: uninit(1), g5: uninit(1), g6: uninit(1)
            ; _0: own(g2)  , _1: own(g3)   , _2: own(g4)  , _3: own(g5)  , _4: own(g6)
            ) =
    _3 := _1;
    _2 := Lt(move _3 < 0);
    case _2 of
      false => jump k3()
      true  =>
        _4 = _1;
        _1 = Neg(move _4);
        jump k3()
  and k3( g17: uninit(1), g18: {int | _ }, g19: uninit(1), g20: uninit(1), g21: uninit(1)
        ;  _0: own(g17) , _1: own(g18)   , _2: own(g19)  , _3: own(g20)  , _4: own(g21)
        ) =
    _0 = _1;
    jump k4(_0)
  in
  jump k0()
```

## CPS - Take 3

One further observation is that locals `_2, _3, _4` are only used in the continuation `k0` and one can push their definition inside
the continuation which translates into fewer bindings in scope and fewer subtyping judgments to satisfy when jumping into a continuation. 
To translate the CFG into this optimized CPS program one would need to do some control flow analysis on the CFG.
This particular transformation could also be easily implemented directly in the CFG because the scope of the optimized variables is contained whiting a single basic block, but it gets trickier if you want, for example, to define a variable that is in scope for a subset of the basic blocks.
But anyway, I don't think this optimization is too relevant because we are already getting some of the data flow analysis information in the form of the `uninit` type annotations, and even though we are indeed creating more bindings during type checking, since it is not sound
for refinements to depend on uninitialized variables, we could easily optimize those bindings away, perhaps in a later optimization phase
directly in the VC.

```rust
fn abs(g0: int; _1: own(g0)) -> {int | V >= 0} ret k6(g1: int; own(g1)) =
  let _0 = alloc(1) in

  letcont k0( g2: uninit(1), g3: {int | _ }; _0: own(g2)  , _1: own(g3)) =
    let _3 = _1 in
    let _2 = move _3 < 0 in
    case _2 of
      false => jump k3()
      true  =>
        let _4 = _1 in
        _1 = -move _4;
        jump k3()
  and k3( g17: uninit(1), g18: {int | _ };  _0: own(g17) , _1: own(g18)) =
    _0 = _1;
    jump k4(_0)
  in
  jump k0()
```