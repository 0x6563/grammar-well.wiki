# Custom Error Messages - Design Notes

## Opportunity

*Grammar-Well can provide contextual, actionable error messages instead of exposing grammar internals.*

Current parsing errors expose technical implementation details (terminals and internal rule names) that don't help users understand what went wrong:

```text
Unexpected token: "abc" at line: 11 column: 21
Expected:
"," based on:
	string_list → T_STRING _ ● "," _ string_list
T_WS token based on:
	_.RPT0Nx1.SUBx1 →  ● <T_WS>
```

The opportunity is to transform these into messages that guide users toward solutions by providing semantic context and examples.

## Motivation

*Users think in terms of high-level constructs, not grammar terminals.*

The current error reporting happens at the granular terminal level, but users think in terms of higher-level constructs. When someone writes a lexer rule, they're thinking "I'm defining a token"—but the parser fails deep inside some `string_list` production and reports errors about commas. Users have no way to connect the low-level parse failure to their mental model. Good error messages are essential for foundational language tooling; cryptic errors undermine confidence in the entire toolchain.

## Proposed Solution

*Add metadata blocks with rule aliasing to provide semantic context for error messages.*

Use metadata blocks `[*]` before rules to define human-readable names and examples. Support rule aliasing via `:=` to create semantic "checkpoints" in the grammar without duplication. The parser will maintain a `parent` reference in each state to allow a post-mortem "climb" to find the nearest annotated ancestor.

### Behavior & Examples

*Metadata blocks provide context, aliases avoid duplication.*

```text
[*]
name: token definition
example: tag "T_KEYWORD", "T_IDENTIFIER"
[token_definition]
  | "tag" _ string_list => (...)
  | "open" _ T_STRING => (...)

[*]
name: separator
[comma_alias] := ","

[string_list]
  | T_STRING _ comma_alias _ string_list
```

Error messages become contextual and actionable:

```text
Unexpected token: "abc" at line: 11 column: 21
Expected:
  'separator' (example: ,) within 'string list' (example: item1, item2)
  'open' within 'token definition' (example: open "start_marker")
```

The system works by:

  * Walking up the lineage via parent references to find the nearest rule with metadata.
  * Using that rule's `name` for "within X" context.
  * Showing that rule's `example` to demonstrate correct syntax.

### Runtime Configuration

*The user chooses the error strategy at runtime.*

To support both grammar developers and end-users, the `Parser` will accept an `errorStrategy` configuration:

  * **`technical` (Default)**: The current "rules dump" format. Shows internal production names and the exact state of the Earley dot. Best for debugging the grammar itself.
  * **`semantic`**: Uses the "Nearest Annotated Ancestor" climb. Filters out unannotated noise (like whitespace/comments) and presents only the human-readable names and examples.

<!-- end list -->

```typescript
const parser = new Parser(grammar, { errorStrategy: 'semantic' });
```

### Design Decisions

**Metadata Placement**: Where to keep the "hints"?

  * **Option A**: JSDoc-style comments (too brittle/verbose).
  * **Option B**: Inline after rule name (compact but potentially messy).
  * **Chosen**: **Metadata blocks with `[*]`**. Leverages existing Grammar-Well section patterns, keeps rule definitions clean, and is extensible for future metadata (like types or severity).

**Lineage Tracking**: How to find the "Why"?

  * **Option A**: Search previous columns based on origin index (Post-mortem reconstruction).
  * **Option B**: Store a `parent` reference in every `State` during parsing (Prediction/Completion).
  * **Chosen**: **Option B (Parent Ref)**. This ensures the "climb" follows the exact derivation path taken by the parser. By treating the parent reference as a first-class property of the state, we eliminate ambiguity during error reporting.

[Image of Earley Parser State Chart showing state transitions and backpointers]

**State Uniqueness**: Should identical states with different parents be merged?

  * **Decision**: **No**. If we use a parent reference, state uniqueness is no longer a concern in the traditional sense. If a rule exists with two different parents, they represent two different semantic paths. We assume the language designer is responsible for their design's efficiency; preserving the parent reference ensures we never lose the specific context that led to the current state.

**Aliasing Strategy (Terminal Aliasing)**: How to name terminals?

  * **Option A**: Inline naming (e.g., `"," as "separator"`).
  * **Option B**: Global terminal-to-name mapping section.
  * **Option C**: Explicit `:=` syntax for rule delegation.
  * **Chosen**: **Explicit `:=`**. This treats terminal aliasing as a grammar-level concern. The compiler "materializes" these as unique rules to keep the parser logic simple.

### Trade-offs Analysis

  * **Performance vs. Clarity**: Adding a parent pointer to every State increases memory usage, but provides 100% accurate context for errors.
  * **Compiler vs. Parser**: Materializing aliases in the compiler keeps the "hot path" of the parser simple and fast.
  * **Maintenance**: Examples and names must be maintained to avoid becoming "stale."

*Net assessment: Worth it. The runtime toggle (`technical` vs `semantic`) solves the dual-audience problem: keep it technical for grammar devs, but semantic for end users.*

## Approach & Scope

### Development Approach

1.  **Extend Lexer/Parser**: Recognize `[*]` metadata blocks and the `:=` operator.
2.  **Compiler Materialization**: When `[A] := [B]` is found, create a unique rule for `A` that mirrors `B`'s productions.
3.  **State Lineage**: Update the `State` class in `src/parser` to hold a `parent` reference, populated during Prediction and Completion.
4.  **The "Climb"**: Build the error generation logic that traverses the parent chain until metadata is found.
5.  **Runtime Strategy Toggle**: Add the configuration option to the Parser constructor.

### Scope Boundaries

  * **Included**: Metadata blocks, rule delegation (`:=`), lineage tracking, runtime format selection.
  * **Excluded**: Complex error recovery strategies, automated validation of example strings, or integration with the TypeScript type system.

## Unresolved Decisions
None at the moment

## Personal Notes

### Concerns

  * Memory overhead for extremely large files due to parent references.
  * Authors might not invest the effort in good metadata, leading to inconsistent error quality.

### Alternatives Not Pursued

  * **Automatic context inference**: "Smart" systems that try to detect "meaningful" rules are usually hacky. Explicit metadata is more predictable.
  * **Inline error productions**: Clutters the grammar syntax and introduces parsing ambiguities.

### Confidence Level

  * **High**: Lineage tracking with parent references is the correct architectural choice for Earley context.
  * **Medium**: The ergonomics of using `:=` for every small terminal alias.

-----

*Status: Draft*
*Last Updated: December 2025*