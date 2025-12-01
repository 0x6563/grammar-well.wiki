# Custom Error Messages - Design Notes

## Opportunity

*Grammar-Well can provide contextual, actionable error messages instead of exposing grammar internals*

Current parsing errors expose technical implementation details that don't help users understand what went wrong:

```
Unexpected token: "abc" at line: 11 column: 21
Expected:
"," based on:
	string_list → T_STRING _ ● "," _ string_list
T_WS token based on:
	_.RPT0Nx1.SUBx1 →  ● <T_WS>
T_COMMENT token based on:
	_.RPT0Nx1.SUBx1 →  ● <T_COMMENT>
"open" based on:
	token_definition →  ● "open" _ T_STRING
"close" based on:
	token_definition →  ● "close" _ T_STRING
"tag" based on:
	token_definition →  ● "tag" _ string_list
```

The opportunity is to transform these into messages that guide users toward solutions by providing semantic context and examples.

## Motivation

*Users think in terms of high-level constructs, not grammar terminals*

The current error reporting happens at the granular terminal level, but users think in terms of higher-level constructs. When someone writes a lexer rule, they're thinking "I'm defining a token" - but the parser fails deep inside some `string_list` production and reports errors about commas and T_STRING tokens.

Users have no way to connect the low-level parse failure to their mental model of what they were trying to write. This makes Grammar-Well frustrating to use and creates a barrier to adoption. Good error messages are essential for foundational language tooling - when parsers produce cryptic errors, it undermines confidence in the entire toolchain.

## Proposed Solution

*Add metadata blocks with rule aliasing to provide semantic context for error messages*

Use metadata blocks before rules to define human-readable names and examples. Support rule aliasing to create semantic wrappers without grammar duplication. Error messages automatically use the nearest annotated ancestor for context.

### Behavior & Examples

*Metadata blocks provide context, aliases avoid duplication*

```well
[*]
name: token definition
example: tag "T_KEYWORD", "T_IDENTIFIER"
[token_definition]
  | "tag" _ string_list => (...)
  | "open" _ T_STRING => (...)
  | "close" _ T_STRING => (...)

[*]
name: configuration settings
example: key: value, another: "string"
[config_kv_list] := kv_list

[*]
name: lexer state properties  
example: default: tag "T_WORD"; transition: "set"
[lexer_kv_list] := kv_list
```

Error messages become contextual and actionable:

```
Unexpected token: "abc" at line: 11 column: 21
Expected:
  ',' within string list (example: item1, item2, item3)
  'open' within token definition (example: open "start_marker")
  'close' within token definition (example: close "end_marker")
  'tag' within token definition (example: tag "T_KEYWORD")
```

The system works by:
- Walking up the call stack to find nearest rule with metadata
- Using that rule's `name` for "within X" context
- Showing that rule's `example` to demonstrate correct syntax
- Filtering out unannotated tokens (like `T_COMMENT`, `T_WS`) in `annotated_only` mode

Rule aliasing with `:=` avoids duplicating grammar logic for context-specific wrappers:
```well
# Same underlying rule used in different contexts
[config_kv_list] := kv_list   # "within configuration settings"
[lexer_kv_list] := kv_list    # "within lexer state properties"
```

### Design Decisions

**Metadata Placement**: `[*]` blocks before rules vs inline annotations
- **Before rules with `[*]`**: Clean separation, familiar block syntax, extensible for future metadata
- **Inline after rule name**: More compact, closer to usage point
- **Chosen**: `[*]` blocks leverage existing Grammar-Well section patterns and keep rule definitions clean

**Rule Delegation Syntax**: How to create semantic aliases without duplication
- **Duplicate rules**: Create separate `config_kv_list`, `lexer_kv_list` rules with identical productions
- **Infer from single symbol**: Treat `| kv_list` as implicit delegation
- **Explicit `:=` syntax**: Clear delegation operator distinct from `=>`
- **Chosen**: Explicit `:=` makes intent obvious and self-documenting, though inference could work for simple cases

**Error Format**: Single message vs list of possibilities
- **Single message**: Try to identify most relevant error and show only that
- **List format**: Show all valid expectations with context
- **Chosen**: List format - some errors genuinely have multiple valid resolutions

**Context Inference**: Automatic vs explicit context tracking
- **Smart inference**: Try to detect "meaningful" vs "structural" rules automatically
- **Always use nearest ancestor**: Simple walking up call stack
- **Chosen**: Simple nearest-ancestor approach - "smart" systems require hacky workarounds

### Trade-offs Analysis

- **User experience vs maintenance burden**: Provides clear, actionable errors but requires grammar authors to write and maintain metadata. Examples can become stale as grammar evolves.

- **Flexibility vs consistency**: Runtime format options (`annotated_only`, `no_context`) allow serving different audiences but could lead to inconsistent error quality if metadata coverage is spotty.

- **Explicitness vs verbosity**: The `:=` delegation syntax is clear but adds extra syntax. Could potentially infer delegation from single-symbol rules, but explicit is more self-documenting.

*Net assessment: Worth it for grammars targeting end users, but optional nature means simple grammars can skip the overhead. The runtime configurability solves the dual-audience problem elegantly.*

## Approach & Scope

*Start with basic metadata, defer terminal aliasing*

### Development Approach
1. Extend Grammar-Well lexer/parser to recognize `[*]` metadata blocks
2. Implement `:=` delegation syntax for rule aliasing  
3. Build error message generation with runtime format options
4. Test with existing grammars to validate the approach feels natural
5. Add terminal aliasing system once core metadata system is proven

The riskiest part is the terminal aliasing mechanism - unclear how terminals should get friendly names. Start without it and see what patterns emerge from usage.

### Scope Boundaries

**Included:**
- Metadata blocks with `name` and `example` properties
- Rule delegation via `:=` syntax  
- Runtime error format configuration (`annotated_only`, `no_context`)
- Automatic context propagation from nearest aliased ancestor

**Excluded (initially):**
- Terminal aliasing mechanism (design unclear)
- Complex error recovery strategies
- Conditional error messages or advanced templating
- Integration with type system (separate concern)

## Unresolved Decisions

1. **Terminal Aliases**: How should terminals get friendly names? Separate metadata blocks for terminals like `","` → `"separator"`? Configuration section mapping? Inline annotations?

2. **Non-terminal Propagation**: Should expected non-terminals use their own metadata instead of showing the rule name? For example, if `[alias_import]` has metadata, should errors show `alias import (example: * as alias) within import statement` or just `alias_import within import statement`? This could provide richer context but complicates the "nearest metadata" logic.

   **Example scenario**: For invalid code `import # from path;`, we might want:
   ```
   Expected:
     alias import (example: * as alias) within import statement (example: import a from 'string')
     object destructuring (example: { a, b }) within import statement (example: import a from 'string')
   ```
   
   But with non-terminal metadata propagation, the error system would stop at `alias_import`'s metadata and never show the `import_statement` context. This creates ambiguity issues - object destructuring appears in both import statements AND variable declarations, so losing the "within import statement" context could be misleading.
   
   Without non-terminal propagation, the error would be:
   ```
   Expected:
     '*' within alias import (example: * as alias)
     '{' within object destructuring (example: { a, b })
   ```
   
   This provides focused detail on the immediate construct but loses the higher-level statement context entirely.
   
   **Possible solution**: Allow marking some metadata as "non-terminal" - the error propagation continues walking up the ancestor chain even after finding these examples, until it reaches a rule marked as providing statement/expression context. This would let sub-constructs provide rich detail while still showing higher-level framing.

3. **Error Precedence**: When multiple aliased rules could match in the call stack, which `name` gets used for "within X" context? Nearest? Most specific? User-configurable priority?

4. **Delegation Syntax**: Keep explicit `:=` or infer from single-symbol rules? Could support both but might create confusion about when to use which.

## Personal Notes

*This feels like the right level of complexity*

### Concerns
- Metadata becoming stale as grammar evolves - examples could become misleading over time
- Grammar authors might not invest effort in good metadata, leading to inconsistent error quality across different grammars
- The `[*]` sigil might feel heavy compared to Grammar-Well's existing syntax, though it follows the section pattern
- Terminal aliasing problem feels undercooked - need real usage to understand the right pattern

### Alternatives Not Pursued
- **JSDoc-style comments**: Too verbose and would require complex comment parsing. The `[*]` block is cleaner.
- **Automatic context inference**: "Smart" systems that try to detect meaningful vs structural rules inevitably require special cases and hacks. Keep it simple and explicit.
- **Inline error productions**: Would clutter grammar syntax with error-specific rules and create parsing ambiguities
- **Global errors section**: Mapping error IDs to messages is too disconnected from the rules themselves

### Confidence Level
- High confidence that the core problem (unhelpful error messages) is worth solving - this is a real barrier to Grammar-Well adoption
- Solid confidence in `[*]` metadata + `:=` delegation approach - feels natural with existing Grammar-Well patterns
- Medium confidence on explicit `:=` vs inference - could go either way
- Low confidence on terminal aliasing - needs design work and real-world validation

---
*Status: Draft*
*Last Updated: November 2024*