# tau-core Language Design Review

## 1. Grammar-Spec Inconsistencies

### 1.1 Guard Action Coverage
**Issue**: The spec states guards can execute `panic!` as an action (spec/language-spec.md:206, 213), but the grammar's `guardAction` rule (grammar/TauCore.g4:136-140) doesn't explicitly list it. While `panic!` is technically an expression and thus covered by the `expr` alternative, this indirection is unclear.

**Impact**: Implementers may miss this capability; documentation and grammar should be aligned.

**Recommendation**: Either add explicit `panicExpr` to `guardAction` or clarify in spec comments that panic is reached via the `expr` path.

### 1.2 Match Action Terminology
**Issue**: The spec uses "action" for both guard actions and match arms (spec/language-spec.md:206, 217-221), but these have different production rules in the grammar. The spec doesn't explicitly state whether match arm actions support all guard action forms.

**Recommendation**: Clarify whether match arm actions are identical to guard actions or a subset. Document any differences.

## 2. Ownership Model Limitations

### 2.1 Field Access Restriction
**Issue**: Move-typed fields cannot be accessed via field access syntax (spec/language-spec.md:138). This severely limits ergonomics for common patterns.

```tau
type Person = { name:str, age:i32 }
p:Person = Person.{ name:"Alice", age:30 }
# Can access p.age but NOT p.name
```

**Impact**:
- Forces full record reconstruction even for partial reads
- Makes working with string-containing records cumbersome
- No borrowing in v0 means no workaround

**Recommendation**: This needs immediate attention. Options:
1. Add read-only borrows for field access specifically
2. Implement copy-on-read semantics for immutable access
3. Allow field access that moves the field out (invalidating the struct)
4. Document reconstruction patterns prominently

### 2.2 Partial Move Prohibition
**Issue**: The spec states "implicit partial moves are rejected" (spec/language-spec.md:146), requiring full reconstruction instead of reusing non-moved parts.

**Impact**: Verbosity and potential inefficiency when only one field needs to change.

**Example scenario**: Updating a person's age requires reconstructing the entire record, even though the name hasn't moved.

**Recommendation**: Consider allowing explicit partial reconstruction syntax or structured update expressions in a future iteration.

### 2.3 Move Semantics in Match Scrutineers
**Issue**: The spec states "if it is Move-typed, the value is moved into the match" and "After the match, the scrutinee binding is invalid for Move types" (spec/language-spec.md:231, 237).

**Problem**: For patterns that don't deconstruct (like guards or wildcards), the entire value is moved but not necessarily captured, making the binding invalid even when the value wasn't used.

```tau
r:Result<i32,str> = safe_div(1, 0)
r | Ok(_) -> ^42
  | Err(_) -> ^0
# r is now invalid even though we never extracted the inner values
```

**Recommendation**: Clarify whether this is intentional. Consider allowing non-destructive matches for simple patterns.

## 3. Type System Gaps

### 3.1 No Type Casting
**Issue**: "v0 has no built-in casts" (spec/language-spec.md:94, 106). This means no `i32` to `i64` conversion, no `i32` to `f64` conversion.

**Impact**:
- Cannot compute on mixed numeric types even when semantically valid
- Requires separate functions for each type combination
- Limits practical numeric programming

**Recommendation**: Even v0 needs explicit cast functions or operators (e.g., `i64(x)` or `x as i64`).

### 3.2 Generic Constraints
**Issue**: Generics exist (`TypeId<T, U, ...>`) but there's no mention of constraints or bounds.

**Questions**:
- Can generic functions perform any operations on `T`?
- How are Copy/Move properties handled for generic types?
- Are there trait bounds or type classes?

**Recommendation**: Document generic constraints model or explicitly state if generics are purely parametric (no operations on `T`).

### 3.3 Unit Type
**Issue**: Tests return `()` (spec/language-spec.md:170, 196) but the unit type is not defined anywhere in the spec or grammar.

**Questions**:
- Is `()` a built-in type?
- Can functions return `()`?
- What's the syntax for unit values?

**Recommendation**: Add unit type to section 3.1 or clarify that tests are special-cased.

## 4. Module System Underspecification

### 4.1 Import Path Resolution
**Issue**: The spec says "use imports resolve names into the current file's namespace" (spec/language-spec.md:39) but doesn't specify:
- How multi-file projects are organized
- What the root module is
- How `use other::foo` maps to file paths
- Whether there's a project manifest

**Recommendation**: Document module resolution rules, even if minimal for v0.

### 4.2 Visibility Model
**Issue**: No mention of visibility (public/private) for types, functions, or fields.

**Questions**:
- Are all declarations public by default?
- Can other modules access all items?
- Is there any encapsulation?

**Recommendation**: Either state "all items are public in v0" or define a visibility model.

### 4.3 Circular Dependencies
**Issue**: No specification of how circular module dependencies are handled.

**Recommendation**: Explicitly state whether circular imports are allowed or forbidden.

## 5. Control Flow Ambiguities

### 5.1 Match Fall-Through Semantics
**Issue**: "After an arm executes, control continues with the next line unless the action returns or panics" (spec/language-spec.md:233).

**Ambiguity**: If a match arm's action is an expression (not return/panic), control falls through. What happens on subsequent lines if they reference pattern variables from the match?

```tau
r | Ok(v) -> foo(v)
  | Err(e) -> bar(e)
# Next line here: are v and e in scope? Which one?
```

**Recommendation**: Clarify pattern variable scoping beyond the match statement.

### 5.2 Guard Execution Order
**Issue**: Multiple guards can appear sequentially. If earlier guards don't execute (condition false), later guards are reached. However, if a guard action is an expression or assignment, side effects occur.

**Question**: Is it intentional that guards can have side effects in their actions without terminating control flow?

**Recommendation**: Add examples showing guard sequences with side-effecting actions.

### 5.3 Return Coverage Analysis
**Issue**: "Return coverage is enforced at compile time" (spec/language-spec.md:186) and "every path ends in `^expr` or `panic!`" (spec/language-spec.md:244), but no algorithm is specified.

**Questions**:
- How does the compiler prove exhaustiveness?
- Are there cases where valid code is rejected as non-exhaustive?
- What about infinite loops (would never reach return)?

**Recommendation**: Provide formal rules for return coverage analysis or reference an existing algorithm.

## 6. Expression Evaluation Concerns

### 6.1 Short-Circuit Evaluation
**Issue**: The spec lists `||` and `&&` operators (spec/language-spec.md:256) but doesn't specify whether they short-circuit.

**Impact**: For Move-typed values, evaluation order matters significantly.

**Recommendation**: Explicitly state that `&&` and `||` short-circuit (or don't).

### 6.2 Function Call Argument Evaluation Order
**Issue**: "args left-to-right" (spec/language-spec.md:254) specifies evaluation order, but doesn't clarify whether this applies to moves or just side effects.

**Recommendation**: Confirm this means arguments are moved/consumed left-to-right.

### 6.3 Operator Associativity
**Issue**: Spec says "left-assoc" (spec/language-spec.md:256) but the grammar uses star repetition (`*`) for binary operators (grammar/TauCore.g4:170, 174, 178, 182, 186, 190), which typically implies left-associativity in precedence climbing.

**Verification needed**: Confirm the grammar correctly encodes left-associativity for all operators.

## 7. Error Handling Patterns

### 7.1 No Try Operator
**Issue**: `Result<T,E>` is shown as an example type (spec/language-spec.md:318, 334) but there's no `?` operator or convenience syntax for error propagation.

**Impact**: Error-heavy code requires nested matches or guard-return sequences, becoming verbose.

**Example**:
```tau
fn three_ops(): Result<i32,str> =
  r1:Result<i32,str> = op1()
  r1 | Err(e) -> ^Err.(e)
     | Ok(v1) -> # continue...
  r2:Result<i32,str> = op2(v1)
  # ... repeat
```

**Recommendation**: Consider adding early-return syntax for Result types or document idiomatic error handling patterns.

### 7.2 Panic Without Messages
**Issue**: `panic!` has no message in v0 (spec/language-spec.md:265), making debugging difficult.

**Recommendation**: Even if not user-facing, development tooling needs panic context. Consider adding optional panic messages before v1.

## 8. String Handling Limitations

### 8.1 No String Operations
**Issue**: Strings exist but there are no operations: no concatenation, no length, no indexing, no comparison beyond equality (spec/language-spec.md:151-160).

**Impact**: Strings are essentially opaque tokens in v0.

**Recommendation**: Document which string operations are planned for v1. Consider adding minimal operations (concat, length) if strings are to be used practically.

### 8.2 Byte vs. Codepoint Semantics
**Issue**: "Length/indexing are defined on bytes, not codepoints" (spec/language-spec.md:153), but v0 has no indexing operations.

**Question**: Why specify byte semantics for non-existent operations?

**Recommendation**: Either remove this note or clarify it's for future design consistency.

## 9. Test Infrastructure

### 9.1 Test Assertions
**Issue**: Tests use `assert()` (spec/language-spec.md:268-276, 331, 336) but no other testing primitives are defined.

**Missing**:
- No test runners specified
- No way to report test results
- No test discovery mechanism
- No setup/teardown

**Recommendation**: Define minimal test execution model, even if implementation-specific.

### 9.2 Test Panic Behavior
**Issue**: In the example test (spec/language-spec.md:333-336), one arm intentionally panics:
```tau
r | Ok(_) -> panic!
```

**Question**: Is a test that panics considered failed? Or is panic the expected test failure mechanism?

**Recommendation**: Clarify test success/failure model.

## 10. Formatter Enforcement Gap

### 10.1 Grammar vs. Formatter Discrepancy
**Issue**: "The parser is permissive... the formatter defines the canonical representation" (spec/language-spec.md:308), with a suggestion for `--check-format` mode (spec/language-spec.md:309).

**Problem**: This creates two sources of truth:
1. Grammar defines syntactic validity
2. Formatter defines canonical form

**Question**: Can syntactically valid but non-canonical code be rejected by the compiler?

**Recommendation**: Clarify whether non-canonical formatting is a warning or error. Consider making canonical format the only accepted form to maintain "deterministic structure" goal.

### 10.2 Unsorted Imports
**Issue**: Grammar accepts unsorted imports, but formatter requires sorting (spec/language-spec.md:298). The spec says `--check-format` "SHOULD" fail on unsorted imports (spec/language-spec.md:309).

**Ambiguity**: "SHOULD" is weak. Is this a must-have for tooling or optional?

**Recommendation**: Change "SHOULD" to "MUST" or explicitly make it optional.

## 11. Missing Specification Elements

### 11.1 Compilation Model
**Missing**:
- Compilation phases (parse, typecheck, ownership analysis, codegen)
- Whether it's interpreted, compiled, or both
- Target platform (WASM, native, bytecode?)

**Recommendation**: Define execution model, even at high level.

### 11.2 Standard Library
**Issue**: Only `panic!` and `assert` are built-ins (spec/language-spec.md:262-276). No mention of standard library functions.

**Questions**:
- Are there I/O primitives?
- How do you print for debugging?
- String operations?

**Recommendation**: Define boundary between language and runtime/stdlib.

### 11.3 Error Messages
**Issue**: Multiple classes of compile-time errors are mentioned (spec/language-spec.md:38, 44, 50, 142-148, 241-244) but no specification of error message format or content.

**Recommendation**: Consider defining error reporting conventions for tool interoperability.

## 12. Potential Design Issues

### 12.1 Line-Based Constraint Scalability
**Concern**: "No nested blocks" (spec/language-spec.md:11) forces flat structure. While this serves the LLM-friendly goal, complex logic may become awkward.

**Example scenario**: Nested conditionals require sequential guards with inverted logic:
```tau
# Instead of: if A { if B { if C { action } } }
!A ? ^fallback
!B ? ^fallback
!C ? ^fallback
# action here
```

**Question**: Has this been tested on non-trivial programs? Are there refactoring patterns that mitigate awkwardness?

**Recommendation**: Develop and document idiomatic patterns for complex control flow.

### 12.2 Immutable Records Without Field Update
**Issue**: "Records are immutable; there is no field-assignment syntax" (spec/language-spec.md:133) combined with field access restrictions on Move types (spec/language-spec.md:138).

**Problem**: Updating a single field in a record with Move-typed fields requires reconstructing the entire record, but you can't access the old fields to copy them.

**Deadlock example**:
```tau
type Config = { name:str, count:i32 }
cfg:Config = Config.{ name:"test", count:0 }
# Want to increment count but keep name
# Can't access cfg.name because str is Move
# Must... somehow know the original name?
```

**Recommendation**: This is a critical issue. The combination of these restrictions makes certain common operations impossible. Need immediate design revision.

### 12.3 Generic Type Instantiation Syntax
**Issue**: Generics exist but instantiation syntax is unclear. The example shows `Result<i32,str>` (spec/language-spec.md:318, 324, 334) in type position, but what about value construction?

```tau
# Is this valid?
r:Result<i32,str> = Ok.(42)
# Or must it be?
r:Result<i32,str> = Result::Ok.(42)
```

**Recommendation**: Clarify constructor syntax for generic types.

## 13. Documentation Quality Issues

### 13.1 Scattered Semantic Rules
**Issue**: Semantic rules (not grammar) are scattered throughout the spec, sometimes in "Static checks" blocks (spec/language-spec.md:46-50, 239-244), sometimes inline.

**Recommendation**: Consolidate all semantic/static analysis rules into a dedicated section for implementer reference.

### 13.2 Missing Formal Grammar
**Issue**: The ANTLR grammar is provided but precedence and associativity aren't explicitly documented in the spec itself.

**Recommendation**: Include a formal precedence table in the spec for quick reference.

### 13.3 Inconsistent Terminology
**Issue**: The spec uses "line", "statement", and "stmt" somewhat interchangeably (section 5.3 is titled "Line forms (statements)" but grammar uses `stmt`).

**Recommendation**: Choose one primary term and use consistently.

## Summary of Critical Issues Requiring Resolution

1. **Move type field access limitation** (§2.1, §12.2) - Blocks practical record usage
2. **No type casting** (§3.1) - Severely limits numeric programming
3. **Module system underspecification** (§4) - Cannot build multi-file projects
4. **Generic constraints undefined** (§3.2) - Cannot implement generic functions
5. **Match pattern variable scoping** (§5.1) - Ambiguous semantics
6. **Missing unit type definition** (§3.3) - Used but not defined
7. **Error handling verbosity** (§7.1) - Practical concern for intended use

These issues should be addressed before v0 can be considered feature-complete, even for an IR/reasoning layer.
