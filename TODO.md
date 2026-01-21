# tau-core v0 TODO List

Tasks extracted from REVIEW.md, ordered from simple/obvious to complex.

## Phase 1: Quick Documentation Fixes

### 1.1 Type System Definitions
- [x] Define unit type `()` in section 3.1 of spec (§3.3)
  - Is it a built-in type? **YES**
  - Can functions return `()`? **YES**
  - What's the syntax for unit values? **`()` for both type and value**

### 1.2 Grammar-Spec Alignment
- [x] Clarify guard action coverage for `panic!` (§1.1)
  - Added grammar comment explaining panic is reached via `expr` path

- [x] Document relationship between match actions and guard actions (§1.2)
  - Documented that match actions use the same forms as guard actions

### 1.3 Expression Semantics Clarifications
- [x] Document short-circuit evaluation for `&&` and `||` (§6.1)
  - Explicitly stated they short-circuit
  - Noted impact on Move-typed values

- [x] Clarify argument evaluation order (§6.2)
  - Confirmed "args left-to-right" applies to moves

- [ ] Verify operator associativity in grammar (§6.3)
  - Confirm star repetition correctly encodes left-associativity
  - Add verification test cases

### 1.4 Terminology Standardization
- [x] Standardize "line" vs "statement" vs "stmt" usage (§13.3)
  - Chose "line" as primary term
  - Updated spec consistently

### 1.5 String Semantics Cleanup
- [x] Remove or clarify byte semantics note (§8.2)
  - Note already clarifies "v0 has no slicing/indexing ops; this affects future extensions"
  - Kept as-is for future design consistency

### 1.6 Test Infrastructure Clarifications
- [x] Clarify test success/failure model (§9.2)
  - Test passes if completes without panic
  - Test fails if it panics

### 1.7 Formatter Specification
- [x] Change "SHOULD" to "MUST" for check-format (§10.2)
  - Changed to MUST

- [x] Clarify formatter enforcement policy (§10.1)
  - Non-canonical formatting is not a parse error but MUST be rejected by --check-format

## Phase 2: Design Decisions & Documentation

### 2.1 Module System Specification
- [x] Document visibility model (§4.2)
  - All items are public in v0
  - All fields are public
  - No visibility modifiers

- [x] Document module resolution rules (§4.1)
  - Each .tau file is one module
  - Module paths map to file paths
  - Project root contains all sources
  - No project manifest required

- [x] Specify circular dependency handling (§4.3)
  - Circular dependencies are forbidden
  - Compile error if detected

### 2.2 Generic Types Specification
- [x] Clarify generic type instantiation syntax (§12.3)
  - Type parameters inferred from context: `Ok.(42)` is valid
  - No explicit type parameter syntax at construction sites

- [x] Document generic constraints model (§3.2)
  - Purely parametric generics in v0
  - No operations on type parameters
  - Copy/Move determined at instantiation

### 2.3 Control Flow Specification
- [x] Clarify pattern variable scoping beyond match (§5.1)
  - Pattern variables scoped to arm's action only
  - Not visible on subsequent lines after match

- [x] Add examples for guard sequences with side effects (§5.2)
  - Added example with assignment and expression actions
  - Demonstrated fall-through behavior

- [ ] Document return coverage analysis algorithm (§5.3)
  - How does compiler prove exhaustiveness?
  - What about infinite loops?
  - Are there cases where valid code is rejected?

### 2.4 Compilation & Execution Model
- [ ] Define compilation model (§11.1)
  - Compilation phases (parse, typecheck, ownership analysis, codegen)
  - Interpreted, compiled, or both?
  - Target platform (WASM, native, bytecode?)

- [ ] Define boundary between language and stdlib (§11.2)
  - Are there I/O primitives?
  - How do you print for debugging?
  - What's in the language vs runtime?

- [x] Document error message format conventions (§11.3)
  - Added section 11 with error format specification
  - Defined error categories and reporting guidelines

### 2.5 Documentation Quality
- [ ] Consolidate semantic rules into dedicated section (§13.1)
  - Gather scattered "Static checks" blocks
  - Create single reference for implementers

- [x] Add formal precedence table to spec (§13.2)
  - Added complete precedence table with 7 levels
  - Documented associativity for all operators

### 2.6 String Operations Planning
- [ ] Document string operations planned for v1 (§8.1)
  - List planned operations (concat, length, indexing, etc.)
  - Provide roadmap for string functionality

### 2.7 Idiomatic Patterns
- [ ] Document idiomatic patterns for complex control flow (§12.1)
  - Show how to handle nested conditionals
  - Demonstrate refactoring patterns
  - Test on non-trivial programs

## Phase 3: Feature Additions & Design Changes

### 3.1 Type System Extensions
- [ ] **Add type casting** (§3.1) - HIGH PRIORITY
  - Design explicit cast syntax (`i64(x)` or `x as i64`)
  - Support i32↔i64, i32↔f64, f32↔f64 conversions
  - Document conversion semantics (truncation, rounding)
  - Required for practical numeric programming

### 3.2 Error Handling Improvements
- [ ] Add optional panic messages (§7.2)
  - Design syntax: `panic.("message")` or similar
  - Improve debugging experience
  - Should be added before v1

- [ ] Design error propagation syntax (§7.1) - MEDIUM PRIORITY
  - Consider `?` operator for Result types
  - Or document idiomatic error handling patterns
  - Reduce verbosity in error-heavy code

### 3.3 Test Infrastructure
- [ ] Define minimal test execution model (§9.1)
  - Specify test runners
  - Define test result reporting
  - Document test discovery mechanism
  - Consider setup/teardown support

### 3.4 String Operations
- [ ] Add minimal string operations (§8.1) - IF NEEDED
  - Implement concat, length at minimum
  - Consider whether strings should remain opaque in v0
  - Decide based on practical use cases

### 3.5 Ownership Model Fixes
- [ ] Clarify move semantics in match scrutineers (§2.3)
  - Decide if move is always required
  - Consider allowing non-destructive matches for simple patterns
  - Document intentional behavior

- [ ] Design solution for partial move prohibition (§2.2)
  - Consider explicit partial reconstruction syntax
  - Or structured update expressions: `cfg with { count: 1 }`
  - Reduces verbosity when updating single fields

- [ ] **Fix move type field access restriction** (§2.1, §12.2) - CRITICAL
  - Current state: Cannot access Move-typed fields
  - Combined with immutable records creates impossible scenarios
  - Options to consider:
    1. Add read-only borrows specifically for field access
    2. Implement copy-on-read for immutable access
    3. Allow field access that moves field out (invalidates struct)
    4. Add structured destructuring syntax
  - This blocks practical record usage and must be resolved

## Priority Summary

**Blocking Issues** (Must resolve for v0):
1. Move type field access restriction (§2.1, §12.2)
2. Type casting (§3.1)
3. Define unit type (§3.3)
4. Module resolution rules (§4.1)
5. Generic constraints model (§3.2)

**High Priority** (Should resolve for v0):
6. Pattern variable scoping (§5.1)
7. Return coverage algorithm (§5.3)
8. Compilation model (§11.1)
9. Error propagation syntax or patterns (§7.1)

**Medium Priority** (Nice to have for v0):
10. All Phase 1 documentation fixes
11. Visibility model (§4.2)
12. Test execution model (§9.1)
13. Panic messages (§7.2)

**Lower Priority** (Can defer to v1):
14. String operations (§8.1)
15. Partial move improvements (§2.2)
16. Idiomatic pattern documentation (§12.1)
