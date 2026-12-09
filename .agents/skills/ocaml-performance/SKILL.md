---
name: ocaml-performance
description: Diagnose and reduce OCaml latency, allocation, and GC pressure in hot paths. Use for frame-time spikes, minor-GC outliers, ctypes/libffi overhead, float boxing, list copying, large-collection algorithms, and measuring whether a cache is justified.
---

# OCaml Performance

Measure allocation and latency before optimizing. Keep one focused change per round, keep correctness tests green, and revert changes that do not measurably help. Do not introduce a cache unless measurement shows it is necessary and the invalidation contract is explicit.

## Measure first

- Use `Gc.allocated_bytes ()` around a frame, request, or operation to attribute allocation by pipeline stage. Instrumentation itself allocates when it performs float arithmetic; prefer capturing integers/floats and printing outside the measured region.
- Treat medians and tails separately. A hot path can have a good median while minor-GC spikes dominate p95. Track bytes/frame or bytes/request alongside p50/p95.
- Use enough repetitions for p95. Small samples such as n=10 make p95 effectively the maximum and are useful only for directional comparison.
- Watch for benchmark fixture pollution. Restore a clean fixture before controlled comparisons, especially when operations mutate the data set.

## Allocation rules of thumb

- Floats are boxed when bound as ordinary OCaml values or stored in tuples and most records. Arithmetic in arguments to float-record fields can often be written unboxed by the compiler; separate `let x = float_expr` bindings often allocate.
- Records whose fields are all floats are represented efficiently, but each copied or updated record still allocates. Reuse immutable snapshot objects only when every field is unchanged; allocate a fresh snapshot when any field changes.
- `List.rev`, `List.append` (`@`), `Array.of_list`, and repeated list concatenation copy spine cells. Two reversals cancel logically but still allocate twice; remove them when no intermediate mutation requires the copy.
- `Hashtbl.find_opt` allocates an option box on hits. Exception-style `Hashtbl.find` can be appropriate in tight loops when absence is exceptional and the table shape already uses exceptions locally.
- `Hashtbl.replace` inserts a fresh bucket even when replacing an existing key. Check membership first in hot loops if duplicate inserts are common.
- Minor heap sizes in `OCAMLRUNPARAM` are measured in words, not bytes. On 64-bit OCaml, `s=1M` is 8 MiB and `s=16M` is 128 MiB per domain.

## ctypes and foreign calls

- `Ctypes.Foreign.foreign` uses the libffi dynamic invocation layer. It is flexible but not free; upstream reports show dynamic calls can be many times slower than generated or hand-written C stubs.
- In ctypes, `foreign ~stub:true` does not mean generated C stubs. It only controls missing-symbol behavior, so the call still goes through the dynamic foreign-function machinery.
- Measure simple foreign calls in the real linked binary. In one GL binding hot path, integer-only ctypes calls allocated hundreds of bytes per call and pointer-conversion calls allocated multiple kilobytes per call; wrapping them in direct integer-only C stubs removed most of that per-frame allocation.
- Use generated stubs (`Ctypes.Cstubs`) or small direct C externals for functions called every frame or every element. Keep dynamic ctypes for initialization, rare operations, and non-hot configuration paths.
- A direct C external that does not allocate, raise, call back into OCaml, or access OCaml heap values does not need `CAMLparam`/`CAMLreturn`. If it can allocate or raise, use proper rooting and do not declare it noalloc. Only use `[@@noalloc]` when the function can never allocate, trigger GC, raise, or call back into OCaml.
- Beware argument conversion costs independent of the callee: pointer construction, bigarray views, strings, tuples, and options can dominate simple C calls.

References: [OCaml ctypes foreign-function overhead](https://discuss.ocaml.org/t/foreign-function-overhead/8480), [OCaml ctypes optimisation](https://discuss.ocaml.org/t/ctypes-optimisation/3701), [ctypes Foreign API](https://yallop.github.io/ocaml-ctypes/Foreign.html), [Jane Street: Faster OCaml to C calls](https://blog.janestreet.com/faster-ocaml-to-c-calls/).

## Collection and algorithm review

- Look for accidental quadratic behavior: repeated `List.append`, `List.concat` in loops, repeated indexing with `List.nth`, and scanning an index or table for every item.
- Know storage-order costs. Index-oriented queries that scan a whole index can look fine on small inputs and dominate on production-scale data.
- Batch work when a caller performs a bulk operation. Per-row or per-item worker requests, even when each is cheap, can dominate input latency through allocation and scheduling overhead.
- Preserve object identity when nothing semantically changed. Physical equality fast paths in reconcilers and caches only help if upstream transforms avoid rebuilding untouched records.

## Cache discipline

- Prefer deleting redundant work to adding a cache. A double copy, unnecessary foreign-call conversion, or repeated immutable snapshot allocation is often a direct inefficiency rather than a caching problem.
- If a cache is necessary, document what key invalidates it, whether entries are immutable snapshots or mutable reusable scratch, and whether callers can observe stale values.
- Mutable scratch may be reused only when it never escapes the abstraction boundary. Immutable snapshots shared with callers must not be mutated.
- Reject caches that merely move work to invalidation logic or create aliasing risks without a measured latency or allocation win.

## Verification

- Run the narrowest test suite that covers the changed contract, then the broader gate before committing.
- For renderer/input work, compare both time and allocation: frame latency p50/p95, bytes in layout/paint/render, GC counts, and correctness tests. A timing improvement that doubles allocation is usually not a win.
- Remove temporary probes or keep them behind explicit diagnostic environment variables. Do not commit instrumentation that changes hot-path allocation or timing materially.
