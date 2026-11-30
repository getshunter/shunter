# Quick start

Follow this guide to open a sample Flowbook, step through it in the local debugger, run the same file headlessly with `shunt`, and inspect the HTML report.

## 1. Install the preview

Get the Windows installer or Linux AppImage from the [download page](https://getshunter.github.io/download/). The preview does not currently have a macOS build.

On Windows, the unsigned installer may trigger SmartScreen. If you trust the release, select **More info**, then **Run anyway**. A managed device may block unsigned software.

On Linux, make the AppImage executable and launch it:

```sh
chmod +x Shunter-<version>-x86_64.AppImage
./Shunter-<version>-x86_64.AppImage
```

**Expected result:** Shunter opens on your desktop.

## 2. Open the debugger sample

Download or clone the public Shunter repository, then open [`samples/debugger.flowbook`](../samples/debugger.flowbook) with **File > Open Flowbook...**. Keep `debugger-child.flowbook` beside `debugger.flowbook`.

**Expected result:** the Flowbook appears as a task list in the editor.

## 3. Run it and read the output

Choose **Run Flow** from the toolbar or Run menu.

**Expected result:** every task completes using only local files and commands, and tasks and output appear in the run log.

## 4. Set a breakpoint and step through

Select a task, choose **Toggle Breakpoint**, then start **Run Flow**. When execution pauses, inspect the **Variables**, **Environment**, and **Output** sections in the Debug Inspector. Choose **Step Over** to execute one task or **Continue** to resume.

You can also select any task and choose **Run Selected Task** or **Run From Selected Task** to test a single step or resume partway through a Flow.

**Expected result:** execution pauses at the breakpoint and the inspector shows the state at that task boundary.

<!-- SCREENSHOT: debugger.flowbook paused at a breakpoint with Variables, Environment, and Output visible -->

## 5. Run the same Flowbook headlessly

Download and unpack the standalone `shunt` runner for your platform from the [download page](https://getshunter.github.io/download/) (or use the `shunt` binary installed with the desktop package), then run the same sample from a terminal:

```sh
shunt run samples/debugger.flowbook
```

**Expected result:** `shunt` executes the Flowbook without opening the desktop app and prints the run summary.

## 6. Open the HTML report

Find the report path printed by `shunt`. By default, reports use the Flowbook's filename and the run ID, and are written beside the Flowbook. Open the `.html` file in a browser, or preview the [example build report](https://getshunter.github.io/examples/build-report.html).

**Expected result:** the report shows the run status, task list, timing, and captured output. Review it for paths, command output, and other sensitive details before sharing it. See [Build reports](reports.md) for a tour of all report tabs and sidecars.

If you want to inspect a CMake-based sample next, open [`samples/basic.flowbook`](../samples/basic.flowbook) (it expects a configured `build/` directory). For your own project, continue to [Your first Flowbook](your-first-flowbook.md) or [Running in CI](ci.md).
