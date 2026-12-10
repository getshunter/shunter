# Quick start

Install Shunter, try the bundled debugger sample, then step through its first run. No repository checkout, development tools or PATH changes are needed.

## 1. Install and launch

Get the Windows installer or Linux AppImage from the [download page](https://getshunter.github.io/download/). The preview does not currently have a macOS build.

On Windows, run the installer and leave **Launch Shunter** selected on its final page. The unsigned installer may trigger SmartScreen. If you trust the release, select **More info**, then **Run anyway**. A managed device may block unsigned software.

On Linux, make the AppImage executable and run it:

```sh
chmod +x Shunter-<version>-x86_64.AppImage
./Shunter-<version>-x86_64.AppImage
```

If it reports a FUSE error, run `./Shunter-<version>-x86_64.AppImage --appimage-extract-and-run`.

## 2. Try the sample

On the welcome panel, choose **Try a sample**. Shunter copies the bundled sample to `Documents/Shunter Samples` and opens it with **Step through** selected. The copy is writable, and its `output` folder stays beside the sample.

## 3. Start debugging

Turn off **Settings > Execution > Retain variable values after runs** so each run starts from the sample defaults. Choose **Run > Start Debugging**. Shunter pauses before the first task and shows `Greeting`, `Item`, `ItemIndex` and `FlowId` in Watch.

Choose **Step Over** (F10), then **Step Into** (F11) to enter the loop and nested Flowbook call. Watch `Greeting` change, then choose **Continue** (F5) to finish.

**Expected result:** the sample completes, and output files are written under `Documents/Shunter Samples/output`.

<!-- SCREENSHOT: debugger.flowbook paused at a breakpoint with Variables, Environment, and Output visible -->

## Optional: run the copied sample with shunt

This headless path is for CI use. On Windows, `shunt.exe` is not added to PATH by default, so run it by its full path:

```cmd
%LOCALAPPDATA%\Programs\Shunter\shunt.exe run "<Documents>\Shunter Samples\debugger.flowbook" --flow step
```

On Linux, download the standalone runner archive, or extract the AppImage with `--appimage-extract` and run the extracted runner from the directory where you extracted it:

```sh
./squashfs-root/usr/bin/shunt run "<Documents>/Shunter Samples/debugger.flowbook" --flow step
```

The CLI prints a run summary and writes its HTML report beside the copied Flowbook. Review paths and command output for sensitive details before sharing. See [Build reports](reports.md) for a tour of report tabs and sidecars.

For checkout-only examples, see [samples/basic.flowbook](../samples/basic.flowbook). It expects CMake and a configured `build/` directory. For your own project, continue to [Your first Flowbook](your-first-flowbook.md) or [Running in CI](ci.md).
