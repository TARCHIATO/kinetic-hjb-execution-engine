# Kinetic HJB Execution Engine

## Execution control under a frozen kinetic state

Header-only C++20 execution-rate control with SPSC state publication, RK4 and an optional exact frozen-coefficient solver.

## Expensive state refresh, small consumer query

An accepted state refresh changes friction and macro-volatility inputs for a remaining-horizon control grid. A consumer query supplies current inventory and elapsed execution time. Separating grid construction from rate evaluation makes the update/query cost asymmetry an intentional interface property.

```mermaid
flowchart LR
 A[LOB producer] --> B[Validate state and compute friction]
 B --> C[Build frozen Riccati grid]
 C --> D[Publish coherent snapshot]
 D --> E[Consumer acquires snapshot]
 E --> F[Interpolate coefficient at elapsed time]
 F --> G[Signed rate and metadata]
```

## The Riccati control problem

For $V(t,q)=A(t)q^2/2$ and $\tau=T-t$, $dA/d\tau=2\lambda\sigma_{macro}^2-A^2/(2\eta_{kin})$ with $A(0)=2\Phi$. The signed rate is $v^*=A(T-t)q/(2\eta_{kin})$; positive inventory gives a positive sell rate. Friction is $\eta_{kin}=\mathrm{clamp}(\eta_0(1+\alpha\max(0,\mathrm{tr}\Sigma_{LOB}))/\max(\rho_{LOB},\rho_{min}),\eta_{min},\eta_{max})$. Coefficients are frozen over the remaining horizon at each accepted publication. RK4 is the default; exact integration is valid only for the frozen-coefficient model. Allocation/concurrency contracts apply to documented methods. Discrete lots, cash and participation limits are downstream responsibilities.

## Producer and consumer implementation

include/kinetic_hjb/, tests/, examples/, benchmarks/

[Detailed technical notes](docs/TECHNICAL_NOTES.md) document the implementation and model boundaries.

## Economic convention and interface boundaries

The quadratic value approximation yields a rate proportional to inventory. Positive inventory produces a positive sell rate under this API. Risk, terminal urgency and volatility change the Riccati solution. Friction enters both the nonlinear equation and the conversion from coefficient to rate.

| Responsibility | This engine | Caller or downstream execution layer |
| --- | --- | --- |
| State | Validated kinetic snapshot and generation | Instrument and venue mapping |
| Control | Frozen-coefficient grid and signed rate | Discrete quantity and price |
| Concurrency | One producer and one consumer | Scheduling, affinity and end-to-end admission |
| Constraints | Numeric guards and snapshot-lifetime policy | Cash, participation, fees and fill feasibility |

Optimality applies to the stated continuous quadratic problem with its coefficient assumptions. An executable policy also needs the downstream constraints.

## Query cost after preparation

The query acquires a snapshot and interpolates its coefficient. The following values normalize 64-call batch timings, so the timer samples batches rather than independent nanosecond requests.

## Performance & Quantitative Results

**Measurement protocol.** Apple M2, macOS 15.7.3, AppleClang 17, C++20 Release unless stated otherwise. The retained local runs had no CPU pinning or frequency control. The harness times 2,000 batches of 64 updates per policy and grid size, then normalizes each batch duration per call.

| Grid nodes | RK4 p50 (ns) | Exact p50 (ns) | RK4 p99 (ns) | Exact p99 (ns) | Ratio of medians |
| --- | ---: | ---: | ---: | ---: | ---: |
| 32 | 501.95 | 104.17 | 1024.08 | 108.72 | 4.82× |
| 64 | 833.98 | 225.27 | 884.77 | 236.33 | 3.70× |
| 128 | 1796.88 | 563.80 | 2108.08 | 670.58 | 3.19× |

![RK4 and exact frozen-coefficient update timings at 32, 64 and 128 nodes](docs/figures/riccati-update-scaling.svg)

### Interpretation

At **64 nodes**, the exact frozen-coefficient policy reduced median update time from **833.98 ns to 225.27 ns**. Update cost rises with grid size under both policies. Query timings in the raw log are amortized batch costs and should be interpreted separately from the work of refreshing a grid.

### Validation and model limits

The **11-case base suite** includes numerical and analytic-reference comparisons. The native profile with the code-generation audit passed **12 cases**. The exact formula removes time-stepping error for the specified frozen Riccati coefficients at the evaluated nodes. Finite precision, lookup interpolation and coefficient changes within an execution horizon are separate sources of error. A model comparison with time-varying liquidity is needed to quantify the latter. [Raw benchmark](docs/BENCHMARK.log) · [Numerical test](tests/test_reference.cpp) · [Optional profiles](docs/OPTIONAL_CONFIGURATIONS.md).

![Amortized query time for RK4 and exact snapshots across three grid sizes](docs/figures/riccati-query-cost.svg)

### Error budget behind the policy choice

1. **Time integration.** RK4 approximates the Riccati flow. The exact policy evaluates the frozen-coefficient solution.
2. **Interpolation.** Both policies expose a finite grid to the consumer, so off-node lookup can retain interpolation error.
3. **Changing liquidity.** Coefficients remain frozen between publications. Fast market changes can dominate the modeling error even with an accurate ODE solve.
4. **Realization.** The rate still needs conversion into an admissible order and a fill process.

The measured update reduction concerns computation under the shared model. It does not quantify the economic cost of delayed refreshes. Query values around one or two nanoseconds also require care because batching, inlining and timer resolution shape the observation. Coherent-evaluation tests and code-generation audits provide complementary implementation checks.

## Build & Usage

CMake 3.20+, C++20, Threads. Benchmarks and code-generation audits are optional.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DKINETIC_HJB_ENABLE_CODEGEN_AUDIT=OFF -DKINETIC_HJB_BUILD_BENCHMARKS=ON
cmake --build build --parallel 4
ctest --test-dir build --output-on-failure
./build/examples/kinetic_hjb_example
```

The [local validation record](docs/LOCAL_VALIDATION.md) gives the tested configuration and the scope of its checks.


Benchmark used for the reported measurement:

```sh
./build/benchmarks/kinetic_hjb_benchmark
```

The optional profiles were qualified on the documented host; see [configuration results](docs/OPTIONAL_CONFIGURATIONS.md). Non-host SIMD was rejected explicitly, not benchmarked.

## Related Work & Documentation

- [Technical notes](docs/TECHNICAL_NOTES.md).
- Companion project: [macro-scale-bridge](https://github.com/TARCHIATO/macro-scale-bridge).
- [Numerical Accuracy and Model Misspecification in Optimal Execution](docs/NUMERICAL_ACCURACY_AND_MODEL_MISSPECIFICATION.md).

License: [MIT](LICENSE), copyright (c) 2026 Maximilien Herygers. Existing third-party licenses and notices remain applicable.
