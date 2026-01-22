# tau-core v0 Remaining Work - Design Decisions

This document outlines the open design questions that require decisions before v0 can be finalized.

---

## CRITICAL: Must Resolve for v0

### 1. Field Access for Move-Typed Fields (§2.1, §12.2)

**Current Problem**: Move-typed fields (like `str`) cannot be accessed via field syntax. Combined with immutable records, this makes common operations impossible.

```tau
type Person = { name:str, age:i32 }
p:Person = Person.{ name:"Alice", age:30 }
# Can access p.age (Copy)
# CANNOT access p.name (Move) - compile error
# Cannot reconstruct: need to access p.name to copy it!
```

**Open Question**: How should field access work for Move types?

**Option A: Allow field access that moves the field out (partial move)**
- Syntax: `n:str = p.name` moves the field, invalidating `p.name` but leaving `p.age` accessible
- Pro: Simple, explicit
- Con: Partial invalidation is complex to track; goes against "no partial moves" rule

**Option B: Add read-only borrows for field access only**
- Syntax: `n:str = p.name` creates a borrow (temporary reference)
- Pro: Ergonomic, matches expectations
- Con: Introduces borrowing to v0 (conflicts with "no borrows yet" principle)

**Option C: Implement copy-on-read for immutable access**
- Syntax: `n:str = p.name` clones/copies the string
- Pro: Simple semantics, no borrowing
- Con: Hidden allocation/copy (not explicit); expensive for large strings

**Option D: Require explicit destructuring syntax**
- Syntax: `Person.{ name:n, age:a } = p` to extract fields
- Pro: Explicit, no partial moves
- Con: Verbose; doesn't solve the reconstruction problem

**Option E: Add structured update expressions**
- Syntax: `p2:Person = p with { age: 31 }` keeps other fields
- Pro: Solves reconstruction problem elegantly
- Con: Still need field access for reading; doesn't fully solve the issue

**Are there more options?** Yes - combinations like "Option D + Option E" or "allow borrows only for reading, not for general use"

**Recommendation**: This is blocking practical use. Suggest **Option B (minimal borrows)** or **Option C (copy-on-read)** as they're simplest to implement and explain. Option B is more aligned with future Rust-like semantics.

---

## HIGH PRIORITY: Strongly Recommended for v0

### 2. Type Casting (§3.1)

**Current Problem**: No way to convert between numeric types. Cannot do `i32` to `i64`, `i32` to `f64`, etc.

```tau
x:i32 = 42
y:i64 = ???  # No way to convert x to i64
```

**Open Question**: What syntax should be used for type casting?

**Option A: Constructor-style casting**
- Syntax: `y:i64 = i64(x)`, `f:f64 = f64(5)`
- Pro: Looks like type constructors, consistent with function call syntax
- Con: May confuse with hypothetical i64 constructor function

**Option B: `as` keyword casting**
- Syntax: `y:i64 = x as i64`, `f:f64 = 5 as f64`
- Pro: Clear intent, familiar from Rust/TypeScript
- Con: Adds keyword; infix syntax is different from other operations

**Option C: Dot-notation casting**
- Syntax: `y:i64 = x.i64()`, `f:f64 = 5.f64()`
- Pro: Consistent with constructor syntax `Ok.(x)`
- Con: Awkward for primitive types; reads strangely

**Are there more options?** Yes - could use `cast<i64>(x)` generic function style, or `i64.(x)` to match constructor syntax

**Conversion Semantics**: Need to specify:
- i32→i64: Zero-extend or sign-extend? (Answer: sign-extend for signed types)
- i64→i32: Truncate or panic on overflow? (Recommend: panic on overflow for safety)
- int→float: Exact or rounded? (Answer: exact if representable, round if not)
- float→int: Truncate, round, or floor? (Recommend: truncate toward zero, panic on NaN/infinity)

**Recommendation**: **Option A (constructor-style)** is simplest and most consistent with tau-core's explicit style. Alternatively **Option B** if you want clear distinction from regular functions.

---

### 3. Error Propagation (§7.1)

**Current Problem**: Handling Result types is verbose without propagation syntax.

```tau
fn three_ops(): Result<i32,str> =
  r1:Result<i32,str> = op1()
  r1 | Err(e) -> ^Err.(e)
     | Ok(v1) -> # need to continue in this arm...
  r2:Result<i32,str> = op2(v1)
  r2 | Err(e) -> ^Err.(e)
     | Ok(v2) -> # ...
  # Very verbose for multiple operations
```

**Open Question**: Should v0 include error propagation syntax?

**Option A: Add `?` operator (like Rust)**
- Syntax: `v1:i32 = op1()?` automatically returns early on Err
- Pro: Concise, familiar pattern
- Con: Adds operator; only works with Result types; requires type-aware desugaring

**Option B: Add `try` expression form**
- Syntax: `v1:i32 = try op1()` or `v1:i32 = try op1() else ^Err.(e)`
- Pro: More explicit than `?`, keyword-based
- Con: Adds keyword; still requires special handling

**Option C: Document idiomatic patterns, defer syntax to v1**
- No new syntax; show how to write clean error handling with matches
- Pro: Keeps v0 minimal, assess real-world need first
- Con: Verbose, may discourage Result usage

**Option D: Add a guard-based shorthand**
- Syntax: `r1 is Err(e) ? ^Err.(e)` with pattern-based guards
- Pro: Uses existing guard syntax, more general
- Con: Requires pattern guards (not in spec yet)

**Are there more options?** Yes - could add match expressions (not just statements), or an `unwrap_or_return` built-in

**Recommendation**: **Option C (defer to v1)** unless real-world usage shows critical need. If adding now, **Option A (`?` operator)** is most proven design.

---

## MEDIUM PRIORITY: Good to Have for v0

### 4. Panic Messages (§7.2)

**Current Problem**: `panic!` has no message, making debugging difficult.

**Open Question**: Should panic support optional messages in v0?

**Option A: Add message syntax `panic.("message")`**
- Syntax: `panic.("division failed")`
- Pro: Matches constructor syntax pattern `Ok.(x)`
- Con: Unusual syntax for panic

**Option B: Add message with traditional call syntax `panic("message")`**
- Syntax: `panic("division failed")`
- Pro: Familiar, looks like function call
- Con: `panic` is not a function (it's bottom type); `!` suffix gets lost

**Option C: Keep `panic!` no-arg, add `panic_with!` or similar for messages**
- Syntax: `panic!` (no message) or `panic_with!("message")`
- Pro: Backwards compatible, explicit choice
- Con: Two panic forms may be confusing

**Option D: Make panic always take a message**
- Syntax: `panic!("message")` is required
- Pro: Forces good error messages
- Con: Breaking change from current spec; more verbose

**Are there more options?** Yes - could use `panic.{ msg: "text" }` record-style, or make message optional: `panic!` or `panic!("msg")`

**Recommendation**: **Option A** for consistency with language style, or **Option D** to enforce good practices (with `panic!` keeping compatibility as alias for `panic!("")`).

---

### 5. Compilation Model (§11.1)

**Current Problem**: Spec doesn't define how code is executed or what target platform is used.

**Open Question**: What is tau-core's execution model?

**Option A: Bytecode VM/interpreter**
- Compilation: tau → bytecode → execute in VM
- Pro: Portable, easy to embed, good for IR/reasoning layer
- Con: Runtime required, may be slower

**Option B: Native compilation**
- Compilation: tau → LLVM IR or native code → executable
- Pro: Fast execution, standalone binaries
- Con: More complex toolchain, platform-specific

**Option C: WebAssembly compilation**
- Compilation: tau → WASM → execute in browser/runtime
- Pro: Portable, sandboxed, good for tools
- Con: Requires WASM runtime, limited I/O

**Option D: Multiple backends (interpreter + compilation)**
- Support both interpretation (for development) and compilation (for production)
- Pro: Flexible, best of both worlds
- Con: More implementation work, need to maintain consistency

**Option E: Transpilation to another language**
- Compilation: tau → JavaScript/Python/Rust/etc. → use existing runtime
- Pro: Leverage existing ecosystems, faster to bootstrap
- Con: Debugging is harder, depends on target language semantics

**Are there more options?** Yes - could do JIT compilation, or source-to-source transformation within tau ecosystem

**Recommendation**: Given "IR/reasoning layer" focus, **Option A (bytecode/interpreter)** or **Option D (interpreter + optional compilation)** seems most aligned. For prototyping, **Option E (transpile to existing language)** could be pragmatic.

---

### 6. Return Coverage Analysis Algorithm (§5.3)

**Current Problem**: Spec says "return coverage is enforced" but doesn't specify how.

**Open Question**: How does the compiler prove that all paths end in `^expr` or `panic!`?

**Option A: Conservative flow analysis (reject some valid programs)**
- Every function body must have a reachable return/panic as last statement
- Sequential guards: if no guard returns, require explicit return at end
- Match: if match can fall through, require explicit return after
- Pro: Simple to implement, predictable
- Con: Rejects some valid programs (e.g., exhaustive match with all returns)

**Option B: Precise control flow analysis (accept all valid programs)**
- Track all paths through function, verify each ends in return/panic
- Exhaustive match with all returning arms = guaranteed return
- Guard sequences: analyze conditions to determine if fall-through possible
- Pro: Accepts more programs, more powerful
- Con: Complex implementation, may still have edge cases

**Option C: Require explicit return at function end (simplest rule)**
- Every function body must end with `^expr` statement
- Matches and guards can return early, but explicit return required
- Pro: Trivial to check, maximally predictable
- Con: Verbose (must write `^result` even when match is exhaustive)

**Are there more options?** Yes - could require annotations like `#[returns]` on exhaustive matches, or allow diverging functions that never return

**Recommendation**: **Option C (require explicit return)** for v0 simplicity and predictability, aligns with "explicit control flow" principle. Can relax to Option B in v1 if needed.

---

### 7. Language vs Standard Library Boundary (§11.2)

**Current Problem**: Only `panic!` and `assert` are specified as built-ins. No I/O, no string operations, no debugging.

**Open Question**: What belongs in the language vs a standard library?

**Option A: Minimal language, everything else is library**
- Language: only `panic!`, `assert`, arithmetic, comparisons
- Library: all string ops, I/O, collections, etc.
- Pro: Clean separation, language is small
- Con: Need to spec stdlib; how to import it? Is it always available?

**Option B: Basic operations in language**
- Language: panic, assert, basic string ops (length, concat), print/debug
- Library: collections, file I/O, advanced features
- Pro: Usable without library, better for IR layer
- Con: Larger language spec, more to implement

**Option C: No stdlib in v0, defer to implementations**
- Language: only what's currently spec'd
- Each implementation can provide its own stdlib
- Pro: Maximum flexibility for IR use case
- Con: Portability issues, no standard way to do I/O

**Are there more options?** Yes - could have "optional standard prelude" that's automatically imported, or built-in primitives with escape hatch for custom implementations

**Specific Sub-Questions**:
1. **Printing/debugging**: Should there be `print()` or `debug()` built-in? Or rely on external runtime?
2. **String operations**: Should `str.length()`, `str.concat()` be in language or library?
3. **Collections**: Arrays, lists, maps - language or library? (Likely library, but need array syntax?)

**Recommendation**: **Option C (no stdlib for v0)** keeps spec minimal for IR layer. Document that implementations MAY provide runtime primitives. For v1, define minimal stdlib with I/O and string operations.

---

## LOWER PRIORITY: Can Defer to v1

### 8. Test Execution Model (§9.1)

**Open Question**: How are tests discovered, run, and reported?

**Option A: Compiler-based test discovery**
- Compiler collects all `test` declarations, generates test runner
- Pro: Integrated, no separate tool needed
- Con: Compiler must know about test execution

**Option B: Separate test runner tool**
- Tool scans source files, invokes test functions
- Pro: Separation of concerns, flexible runners
- Con: Need to coordinate with compilation

**Option C: Implementation-defined**
- v0 spec defines `test` syntax, but not execution
- Each implementation decides how to run tests
- Pro: Maximum flexibility
- Con: No portability for test execution

**Recommendation**: **Option C (implementation-defined)** for v0. Specify that tests are functions with signature `(): ()`, and implementations SHOULD provide a way to run them.

---

### 9. String Operations (§8.1)

**Open Question**: Should v0 include any string operations, or keep strings opaque?

**Option A: Add minimal operations (length, concat, equality)**
- Add `str.length(): i32`, `str.concat(other:str): str`, equality works
- Pro: Strings become actually usable
- Con: Need to specify semantics, implement in all backends

**Option B: Keep strings opaque in v0**
- Strings can only be constructed (literals) and compared for equality
- Pro: Minimalist, defer complexity to v1
- Con: Strings are barely useful

**Option C: Allow construction but specify "external" string operations**
- Language: string literals, equality
- Runtime: implementations MAY provide string operations as external functions
- Pro: Flexibility, can experiment
- Con: No standard string operations

**Recommendation**: **Option B (opaque)** for v0, plan **Option A (minimal ops)** for v1. If strings are critical for IR layer, add minimal ops now.

---

### 10. Move Semantics for Match Scrutineers (§2.3)

**Current Problem**: Matching on Move-typed value invalidates the scrutineer even if patterns don't extract data.

```tau
r:Result<i32,str> = safe_div(1, 0)
r | Ok(_) -> ^42
  | Err(_) -> ^0
# r is invalid here, even though we never used the inner values
```

**Open Question**: Should non-destructive matches keep the scrutineer valid?

**Option A: Always move into match (current spec)**
- Scrutineer is always invalid after match for Move types
- Pro: Simple, consistent rule
- Con: Wasteful when patterns don't extract

**Option B: Only invalidate if pattern bindings are used**
- `Ok(_)` doesn't invalidate, `Ok(x)` does
- Pro: More flexible, less waste
- Con: Complex tracking, not obvious from syntax

**Option C: Require explicit `move` keyword**
- Syntax: `r move | Ok(x) -> ...` for consuming match
- Without `move`, scrutineer remains valid but can only use Copy fields
- Pro: Explicit intent, flexible
- Con: More syntax, need two match modes

**Recommendation**: **Option A (always move)** for v0 simplicity. Can add Option C in v1 if needed.

---

### 11. Partial Move / Record Updates (§2.2)

**Current Problem**: Updating one field requires reconstructing entire record, even when other fields haven't moved.

**Open Question**: Should there be syntax for partial updates?

**Option A: Add structured update syntax**
- Syntax: `p2:Person = p with { age: 31 }` keeps name, updates age
- Pro: Ergonomic, clear intent
- Con: Requires field access to work (see issue #1)

**Option B: Explicit destructure-and-reconstruct**
- Syntax: `Person.{ name:n, age:_ } = p` then `p2 = Person.{ name:n, age:31 }`
- Pro: Explicit, no new syntax
- Con: Very verbose

**Option C: Keep current (full reconstruction only)**
- Must specify all fields: `p2 = Person.{ name:"Alice", age:31 }`
- Pro: Simple, explicit
- Con: Verbose, error-prone if many fields

**Recommendation**: **Option C (no updates)** for v0 simplicity, consider **Option A** for v1 once field access is resolved.

---

## Summary of Critical Path

To make v0 usable as an IR/reasoning layer, the following MUST be resolved:

1. **Field Access for Move Types** (CRITICAL) - Choose between borrows, copy-on-read, or destructuring
2. **Type Casting** (HIGH) - Choose syntax and define conversion semantics
3. **Return Coverage Algorithm** (MEDIUM) - Choose between simple (explicit return required) or precise (path analysis)

The rest can be deferred to v1 or left implementation-defined for v0.
