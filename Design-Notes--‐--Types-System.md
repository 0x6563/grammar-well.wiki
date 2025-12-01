# Design Notes - Types System

## Opportunity
*What specific gap or potential exists?*

Grammar-Well's current postprocessor system requires implicit data modeling. Each postprocessor creates ad-hoc object structures using arbitrary JavaScript, with no way to declare or verify the shape of AST nodes being produced. This leads to maintenance problems when node structures change.

```javascript
// Current problematic experience - scattered implicit structure
[disjunction]
    | sequence => ( [$0] )
    | sequence <disjunction> disjunction => ( [$0].concat($2) )

[unit]
    | <character> => ( { type: 'character', value: $0.value } )
    | <wildcard> => { type: 'wildcard' }  // Inconsistent structure
    | class_escapes => ( $0 )  // What shape does this return?
```

When refactoring node shapes, developers must manually hunt through postprocessors to find all places that create or consume specific node types. There's no static verification that postprocessors return the expected types.

## Motivation
*Why does this matter? What's the impact on users/developers?*

The underlying issues impact core development workflows:
- **Refactoring is error-prone**: Changing node structure requires finding all creation sites manually
- **No consistency enforcement**: Similar nodes (like expressions) may have different field names or structures
- **Hard to maintain**: Node structure exists only in developer's head, not in code
- **Runtime failures**: Type mismatches only surface at parse time, not development time
- **Poor developer experience**: No autocomplete or validation when working with AST nodes

This becomes particularly painful when building complex language parsers where maintaining consistent AST structure is critical for subsequent processing phases.

## Proposed Solution
*High-level approach and key design decisions*

Add a `types` section to Grammar-Well that functions as a TypeScript-like module for AST node definitions and constructor functions. Grammar rules can opt into type safety by declaring return types, which changes postprocessor parsing from bracket-balancing to expression parsing.

Core concept: Explicit data contracts for AST nodes with type-checked constructor functions.

## Behavior & Examples
*How will this actually work in practice?*

```typescript
types {
  interface RegexNode {
    type: string
    location?: SourceLocation
  }
  
  interface DisjunctionNode extends RegexNode {
    type: "disjunction"
    items: RegexNode[]
    negated: boolean
  }
  
  function struct_disjunction(items: RegexNode[], negated: boolean): DisjunctionNode {
    return {
      type: "disjunction",
      items: items,
      negated: negated  
    }
  }
  
  function unwrap_single(items: RegexNode[]): RegexNode | DisjunctionNode {
    return items.length === 1 ? items[0] : struct_disjunction(items, false)
  }
}

grammar {
  // Typed rule - postprocessors must use typed functions
  [disjunction]: RegexNode | DisjunctionNode
    | sequence => unwrap_single($0)
    | sequence "|" disjunction => struct_disjunction([$0, ...$2], false)
  
  // Untyped rule - legacy JavaScript postprocessors allowed  
  [legacy_rule]
    | pattern => ( arbitrary_javascript_here() )
}
```

**Basic usage**: Define interfaces and constructor functions in `types`, reference them in typed grammar rules.

**Edge cases**: Union return types handle conditional construction (single item vs. wrapped list).

**Integration**: Untyped rules continue working unchanged. Typed rules get static verification and generated constructor implementations.

## Design Decisions
*Key choices made and alternatives considered*

**Decision: Type Definition Syntax**

* **Option A - Custom DSL**: Create bespoke syntax tailored to AST node definitions. More concise but requires learning new syntax.
* **Option B - JSON Schema**: Use existing JSON Schema standard. Widely supported with tool ecosystem, but verbose and awkward for function definitions.
* **Option C - TypeScript-like**: Use familiar `interface`/`type`/`function` keywords.
* **Chosen: TypeScript-like** - Provides developer familiarity without learning curve, supports needed features (inheritance, generics), feels natural for function definitions.

**Decision: Distinguishing Typed vs Untyped Postprocessors**

* **Option A - Separate syntax**: Use different operators (`=>` for legacy, `::>` for typed). Explicit and unambiguous, enables type inference for typed postprocessors.
* **Option B - Try-parse approach**: Attempt typed expression parsing first, fall back to bracket-balancing on failure. No syntax changes but confusing error messages.
* **Option C - Type annotation implies mode**: Rules with return type annotations require typed postprocessors, rules without allow legacy JavaScript. Clean but prevents type inference.
* **Chosen: TBD** - Leaning toward Option A (separate syntax) to enable type inference while maintaining clear distinction between typed and legacy postprocessors.

**Decision: AST Node Structure Constraints**

* **Option A - Rich object model**: Allow methods, getters, computed properties on AST nodes. More power but complicates serialization.
* **Option B - Pure data structures**: All nodes must be JSON-serializable (primitives, arrays, plain objects, symbols only).
* **Chosen: Pure data structures** - Simplifies debugging, enables serialization/caching, keeps AST inspectable, matches common practice in parser tooling.

## Trade-offs Analysis

**Benefits:**
* Static verification that postprocessors return expected types
* Centralized node structure definitions enable consistent refactoring
* Self-documenting grammar - node shapes are explicit
* Better developer experience with type-checked constructor functions
* Clean separation of parsing logic and data modeling concerns

**Costs:**
* Additional syntax complexity - new `types` section with TypeScript-like features
* Implementation complexity - need expression parsing for typed postprocessors vs. current bracket-balancing
* Potential performance overhead from function calls vs. inline object literals
* Migration burden for existing grammars (though opt-in mitigates this)

## Approach & Scope
*How to think about building this*

**Development Approach**

Start with Phase 1: Basic types and functions to get core system working. The most critical piece is the parsing strategy - distinguishing between typed and untyped postprocessors based on rule type annotations. This feels least risky since it leverages existing syntax.

Most risky aspect is expression parsing for typed postprocessors, since current system relies on bracket-balancing for arbitrary JavaScript. Need robust expression parser that can handle function calls, conditionals, and parameter passing.

**Scope Boundaries**

**Included in Phase 1:**
- Interface definitions with basic inheritance
- Simple constructor functions with basic expressions
- Type annotations on grammar rules controlling postprocessor parsing mode
- Code generation for constructor function implementations

**Excluded from Phase 1:**
- Generics and complex type features
- TypeScript interface generation for external consumption  
- Type inference (conflicts with parsing strategy)
- Complex control flow in function bodies

**Future phases:**
- Phase 2: Generics, union types, TypeScript output generation
- Phase 3: Advanced features like type inference, complex expressions

## Unresolved Decisions
*Open design decisions requiring resolution*

1. **Function Body Complexity**: How much logic should be allowed in Phase 1 constructor functions? Just simple expressions, or include if/else conditionals?

2. **Built-in Utilities**: Should the system provide utility functions like `merge_arrays`, `flatten`, etc., or require users to define all helpers?

3. **Location Tracking**: How should source location information be automatically threaded through constructor functions?

## Personal Notes
*Hesitations, concerns, and gut feelings*

**Concerns**
* Separate delimiter syntax (`::>`) adds overhead but may be necessary to enable type inference while maintaining clear parsing strategy
* Expression parsing for typed postprocessors adds considerable implementation complexity compared to current bracket-balancing approach
* Function call overhead vs. inline object literals might impact performance for large grammars
* Risk of feature creep - TypeScript-like syntax could lead to pressure for more and more TypeScript features
* Need to decide on postprocessor delimiter strategy before Phase 1 implementation can begin

**Alternatives Not Pursued**
* **Runtime type checking with arbitrary JS**: Keep current postprocessors but add runtime validation. Rejected because it doesn't solve the static verification problem and adds runtime overhead.
* **Separate schema files**: Define types in external JSON Schema or similar. Rejected because it breaks the self-contained grammar model and adds file management complexity.
* **Macro-based approach**: Expand typed constructs to JavaScript at build time. Interesting but adds build step complexity and debugging difficulties.

**Confidence Level**
* **High confidence**: The core problem is real and worth solving - current implicit data modeling is genuinely painful
* **Medium confidence**: TypeScript-like syntax approach feels right, but concerned about implementation complexity  
* **Low confidence**: Postprocessor delimiter strategy needs resolution - separate syntax (`::>`) enables type inference but adds syntax overhead, while type-annotation-based approach is cleaner but limits inference to explicitly typed rules. The scope limitation (no inference from legacy JS) is acceptable - the question is how to enable inference for typed postprocessors.

*Status: Draft*