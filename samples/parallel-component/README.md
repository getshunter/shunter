Run the accompanying Flowbook from the repository root:

```sh
FlowRunner samples/parallel-components.flowbook --flow build --ci none
```

The sample needs CMake on PATH and an installed C++ compiler. Override
`CMakeExe` with its absolute executable path when needed. It configures two
independent build trees under `build/parallel-sample`, then builds them in a
Parallel block with at most two concurrent children. Each component has its
own output directory. `Configuration` defaults to Debug for multi-configuration
generators.
