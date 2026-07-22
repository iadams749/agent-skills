# Quality pass

This is a suggestion-first pass. These findings are about readability and idiom, not correctness, so raise one only when it will confuse a future reader, mislead a consumer of an exported API, or make the codebase harder to navigate as it grows. Do not flag anything `gofmt` or the linter fixes on its own.

## Code style and control flow

- **Deep nesting.** Errors and edge cases handled first with an early return, happy path at minimal indentation. Flag pyramids of `if`.
- **Unnecessary `else`.** When the `if` body ends in `return`, `break`, or `continue`, the `else` is dead weight. Suggest dropping it.
- **Complex boolean conditions.** Three or more operands in one `if` hide the business rule. Suggest extracting named booleans.
- **Uninitialized slices and maps in APIs.** A nil slice serializes to `null` rather than `[]`, which surprises API consumers. A nil map panics on write. Prefer explicit initialization.
- **Positional composite literals** for structs with several fields. Field names survive reordering and additions.
- **Long parameter lists.** Four or more parameters, especially several of the same type, invite call-site mistakes. Suggest an options struct.

## Naming

- **Stutter.** `user.UserID`, `http.HTTPServer`, `client.ClientConfig`. The package already carries the prefix.
- **Non-idiomatic case.** Underscores or `camelCase` where Go uses `MixedCaps`. Initialisms stay all caps: `URL`, `ID`, `HTTP`, not `Url` or `Id`.
- **Getters named `GetX`.** Go getters are just `X()`.
- **Names that fight their scope.** A single-letter name for a long-lived exported value, or a long descriptive name for a one-line loop index. Length should track scope.
- **Exported names that need a doc but do not read clearly on their own.**

## Documentation

- **Exported symbol with no doc comment**, or one that does not start with the symbol's name. Every exported type, func, and package needs a comment that begins with its name.
- **Comments that restate the code** instead of explaining why. Flag the noise, ask for the intent.
- **A behavior change with no matching doc or README update.** New flags, new config, changed defaults.

## Struct and interface design

- **Interface defined at the producer, not the consumer.** Go interfaces belong where they are used. A package that exports an interface only its own type implements is usually premature.
- **Large interfaces.** Many methods force every implementer and every mock to carry all of them. Prefer small, single-purpose interfaces.
- **`any` / `interface{}` where a concrete type would do.** It throws away type safety. Ask what specific type was meant.
- **Wrong receiver type.** A mix of value and pointer receivers on the same type, or a value receiver on a large struct that copies it on every call.
- **Missing compile-time interface check** (`var _ Iface = (*T)(nil)`) where the intent to implement is worth pinning.
