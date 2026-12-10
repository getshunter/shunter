# Samples

These public samples are licensed under the MIT License; see [LICENSE.txt](LICENSE.txt). Copy a sample to a writable folder before editing it, because installed samples may be read-only. The three listed examples and adjacent debugger helper are byte-identical to their source Flowbooks in `samples/`.

| Sample | What it shows | Run | Platform |
| --- | --- | --- | --- |
| [basic.flowbook](basic.flowbook) | Basic command execution, variables and a second Flow that calls the first. | `shunt run samples/basic.flowbook` | Windows and Linux; CMake must be installed and a configured project with a `build/` directory must be the current working directory. |
| [control-flow.flowbook](control-flow.flowbook) | Variables, conditions, try/catch/finally, ignored failure and nested Flow calls. Its `echo` and `exit` commands work on both systems. | `shunt run samples/control-flow.flowbook` | Windows and Linux. |
| [debugger.flowbook](debugger.flowbook) | Start Debugging, step through loops and a nested Flowbook, inspect variables, then continue through Parallel and a deliberate retry. Keep the adjacent [debugger-child.flowbook](debugger-child.flowbook) helper beside it. Output is written to an `output` folder inside the sample folder. | `shunt run "<Documents>/Shunter Samples/debugger.flowbook" --flow step` | Windows and Linux; the optional Python tasks use the bundled runtime. |

The debugger sample's `step` Flow is the recommended first run. Shunter's **Try a sample** command copies it to `<Documents>/Shunter Samples` before opening it, so output is writable and your edits persist there. The other Flows deliberately fail or wait 30 seconds before their one-second timeout; choose one explicitly when exploring those cases in the CLI.

| Starter project | What it shows | Run | Platform |
| --- | --- | --- | --- |
| [CMake starter](cmake-starter/build.flowbook) | Configure a small C++ project, build it, and run CTest. Its adjacent `CMakeLists.txt` and `main.cpp` are the project being built. | `shunt run samples/cmake-starter/build.flowbook` | Windows and Linux; requires CMake and a C++ compiler. |
| [Node starter](node-starter/build.flowbook) | Install dependencies, run a Node test, and create an npm package using `run-command`. The project has no third-party dependencies. | `shunt run samples/node-starter/build.flowbook` | Windows and Linux; requires Node.js and npm. |

See [Quick start](../docs/quick-start.md) for opening a Flowbook in the desktop app and [Your first Flowbook](../docs/your-first-flowbook.md) for building your own.
