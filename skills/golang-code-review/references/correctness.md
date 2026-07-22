# Correctness pass

This is a blocking pass. The failures here cause panics, silent data corruption, and production incidents, so raise them even when the fix is non-trivial. It covers three areas: error handling, defensive safety, and concurrency.

## Error handling

Look for errors that are created, wrapped, and handled exactly once, in the right place.

- **Swallowed errors.** An error assigned to `_` or ignored entirely. Every returned error is either handled or propagated. A deferred `Close()` on a writer whose error is dropped can hide data loss on flush.
- **Handled twice.** An error that is both logged and returned. That produces the same failure logged at every level of the stack. Log it once at the boundary that decides what to do, or wrap and return, never both.
- **Lost context on the way up.** A bare `return err` where the caller cannot tell which operation failed. Wrap with `fmt.Errorf("doing X: %w", err)` so the chain reads top to bottom. Use `%w`, not `%v`, when the caller may need `errors.Is` or `errors.As`.
- **Broken sentinel checks.** String comparison on `err.Error()` instead of `errors.Is`. Type assertion on the error instead of `errors.As`. Both break the moment the error is wrapped.
- **Errors created inside a loop and discarded**, or an `errgroup` whose returned error is never read.
- **panic used for ordinary failure.** Reserve panic for programmer error and truly unrecoverable state. A library that panics on bad input instead of returning an error is a defect.

## Defensive safety

Look for the runtime traps that a type checker will not catch.

- **Nil dereference.** A pointer, map, or interface used before a nil check. Watch the nil interface trap: an interface holding a nil concrete pointer is not equal to `nil`.
- **Nil map write.** Writing to a map that was declared but never made panics. Maps must be initialized before write.
- **Slice aliasing on append.** `append` onto a slice that shares its backing array with another slice can overwrite the other slice's data. Reslicing then appending is the classic form. Copy when the two must stay independent.
- **Concurrent map access.** A map read and written from different goroutines without a lock is a race even if it looks harmless. See the concurrency section.
- **Silent numeric truncation.** Converting `int` to `int32`, `int64` to `int`, or `float64` to `int` drops or wraps the value with no warning. Check the range or the conversion is provably safe.
- **Float equality.** Comparing floats with `==`. Compare against a tolerance instead.
- **`defer` inside a loop.** Deferred calls run at function return, not loop iteration end, so file handles and locks pile up across the whole loop. Move the body into its own function or close explicitly.
- **Mutable state leaking through a struct.** A getter that returns the internal slice or map lets the caller mutate the struct's guts. Return a copy when the field must stay private.
- **Zero value that is not safe to use.** A struct whose zero value panics or misbehaves when a method is called on it. Design the zero value to be usable, or make construction mandatory and document it.

## Concurrency

Look for goroutines that outlive their purpose and shared state that is touched without synchronization. Run the race detector (`go test -race`) whenever the change adds concurrency.

- **Goroutine leaks.** A spawned goroutine with no path to exit: it blocks forever on a channel send or receive, or it never observes `ctx.Done()`. Every goroutine needs a defined way to stop.
- **Data races.** Shared variables, maps, or slices written from one goroutine and read from another without a mutex, channel, or atomic. Mutable package-level globals are a frequent source.
- **Channel ownership.** The sender closes the channel, never the receiver, and never more than once. A closed-channel send panics. Check direction and closure responsibility.
- **Missing context propagation.** A blocking operation that ignores the incoming `context.Context`, so a cancelled request keeps working. Select on `ctx.Done()` in loops and long waits.
- **`time.After` in a loop.** It allocates a timer each iteration that is not collected until it fires, which leaks under load. Use a `time.Timer` you reset, or `time.NewTicker`.
- **Wrong primitive.** A mutex guarding a single counter that an atomic would handle, or channels used where a mutex is simpler. Note it as a suggestion, not a blocker, unless it is actually wrong.
- **WaitGroup misuse.** `Add` called inside the goroutine instead of before it starts, or a missing `Done` on an error path. Prefer `errgroup` when the goroutines can fail.
