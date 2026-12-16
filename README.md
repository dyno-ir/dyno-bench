# Dyno-SV Benchmark Results

Generated from `runs.json` and `artifacts/` by `test/dyno-sv-test/visualize.py`.
Latest run: `3893e4d` at `2026-12-14T10:25:24Z`.

## QoR (Cell Count)
_Gate-level cell count after synthesis._

![QoR cell counts](results/qor.svg)

## Synthesis Time
_Time spent in dyno-opt synthesis for each target._

![Synthesis time](results/synth_time.svg)

## Simulation Time
_Elaboration + compile + all simulation tests._

![Simulation time](results/sim_time.svg)

## Dyno Compile Time
_CMake configure + build time of the dyno checkout itself._

![Dyno compile time](results/compile_time.svg)
