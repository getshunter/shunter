# Quick start

Follow this guide to open a sample Flowbook, run it in the desktop app, try the debugger, and run the same file with `shunt`.

## 1. Install the preview

Get the Windows installer or Linux AppImage from the [download page](https://getshunter.github.io/download.html). The preview does not currently have a macOS build.

On Windows, the unsigned installer may trigger SmartScreen. If you trust the release, select **More info**, then **Run anyway**. A managed device may block unsigned software.

On Linux, make the AppImage executable and launch it:

```sh
chmod +x Shunter-<version>-x86_64.AppImage
./Shunter-<version>-x86_64.AppImage
```

**Expected result:** Shunter opens on your desktop.

## 2. Open the basic sample

Download or clone the public Shunter repository, then open [`samples/basic.flowbook`](../samples/basic.flowbook) with **File > Open Flowbook...**.

**Expected result:** the Flowbook appears as a task list in the editor.

## 3. Run it and read the output

Choose **Run Flow** from the toolbar or Run menu.

**Expected result:** tasks and command output appear in the run log. This sample runs CMake commands and expects a configured project with a `build/` directory in the current working directory. If that project is not available, the first command reports that `build/` is missing; use the debugger sample in the next step to see a passing run.

## 4. Step through the debugger sample

Open `samples/debugger.flowbook`. Select a task, choose **Toggle Breakpoint**, then start **Run Flow**. When it pauses, inspect the **Variables**, **Environment**, and **Output** sections in the Debug Inspector. Choose **Step Over** to execute one task or **Continue** to resume.

**Expected result:** execution pauses at the breakpoint and the inspector shows the state at that task boundary. The sample calls `debugger-child.flowbook`, so keep that file beside `debugger.flowbook`.

<!-- SCREENSHOT: debugger.flowbook paused at a breakpoint with Variables, Environment, and Output visible -->

## 5. Run the same Flowbook headlessly

After installing the runner, run the same sample from a terminal:

```sh
shunt run samples/debugger.flowbook
```

**Expected result:** `shunt` executes the Flowbook without opening the desktop app and prints the run summary. This sample uses only local files and commands.

## 6. Open the HTML report

Find the report path printed by `shunt`. By default, reports use the Flowbook's filename and the run ID, and are written beside the Flowbook. Open the `.html` file in a browser.

**Expected result:** the report shows the run status, task list, timing, and captured output. Review it for paths, command output, and other sensitive details before sharing it.

For a first project Flowbook, see [Your first Flowbook](your-first-flowbook.md). To run it in CI, see [Running in CI](ci.md).
