# Depth pass

This pass covers tests, performance, observability, and modernization. Tests and performance are important: flag missing coverage on new exported paths and obvious allocation hot-spots on latency-sensitive code. Observability and modernization are suggestion-first: raise them when the gap is material or the pattern is clearly outdated.

## Tests

- **New exported behavior with no test.** A new function, method, or code path on the public surface that nothing exercises. This is the most common gap worth raising.
- **Untested error paths.** Tests that cover the happy path and skip every failure branch. The error handling is where bugs hide.
- **Missing edge cases.** Empty input, nil, zero, boundary values, and the largest realistic case.
- **Weak assertions.** A test that runs the code but asserts almost nothing, or asserts on a field that cannot change. It passes without proving anything.
- **Table-driven opportunity.** Several near-identical test functions that a table would make clearer and easier to extend.
- **Assertion scope leaking into subtests.** A shared assertion object or captured loop variable that makes a `t.Run` subtest report against the wrong case.
- **Missing `t.Helper()`** in a test helper, so failures point at the helper instead of the caller.
- **Flakiness risk.** A test that depends on wall-clock timing, goroutine scheduling, or network without isolation. Suggest `synctest`, fake clocks, or `goleak` for goroutine leaks.

## Performance

Do not guess. Performance findings are worth raising when the path is hot and the cost is clear, not on speculation. Ask for a benchmark when the claim is uncertain.

- **Allocation in a hot loop.** A new slice, map, or string built every iteration that could be hoisted or reused. `time.After` in a loop belongs here too.
- **Missing preallocation.** `make([]T, 0, n)` or `make(map[K]V, n)` when the final size is known, to avoid repeated growth and copying.
- **String building by `+=` in a loop.** Use `strings.Builder`.
- **Unnecessary copies.** A large struct passed or ranged by value when a pointer or index would avoid the copy.
- **Wrong data structure.** A linear scan over a slice where a map lookup was intended, or repeated sorting.
- **Premature optimization.** Complexity added for speed with no benchmark behind it. This cuts the other way: flag it as a readability cost.

## Observability

- **New code path with no instrumentation** where the surrounding code has it: a request handler, a background job, an external call with no log, metric, or span.
- **Logging that will not scale.** Unstructured `fmt.Println` or `log.Printf` in code that should use the project's structured logger, or a log line inside a tight loop.
- **A span or metric started and never ended**, or a context not threaded through so traces break.

## Modernization

- **Outdated patterns with a modern replacement.** A hand-rolled loop that `slices` or `maps` now covers, `interface{}` where a generic type parameter fits, `ioutil` (deprecated) instead of `io` and `os`, a manual min or max helper instead of the builtins.
- **Deprecated packages or APIs** still in use. Note the replacement.

Raise these only when the change already touches the code in question. A modernization sweep across untouched code belongs in its own change, not this review.
