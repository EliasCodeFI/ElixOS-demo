# Try ElixOS in your browser

Sign in to GitHub and choose **Code → Codespaces → Create codespace on main**. In the VS Code terminal, run:

```bash
./run-elixos
```

At the ElixOS prompt, try `uname -a`, `ls /`, or `cat /proc/cmdline`. Type `exit` to shut down. Each launch starts a fresh QEMU guest with networking disabled.

The launcher verifies the boot package and both boot files before starting the guest. The batch 4 boot package, its corresponding sources, and the component license notices are available from the [release page](https://github.com/EliasCodeFI/ElixOS-demo/releases/tag/v0.01-batch4).
