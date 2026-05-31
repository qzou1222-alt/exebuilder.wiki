# EXEBUILDER FAQ

## Q: Why does my computer raise `SyntaxError`?

A:

`exebuilder` only supports **Python 3.10+**.

Please check your Python version:

```bash
python --version
```

If your Python version is below 3.10, please upgrade Python:

Visit the [Python Downloads](https://www.python.org/downloads/) page.

If you are already using Python 3.10+, the error may come from your own Python file rather than exebuilder itself.

## Q: Why can't I open the `.exe` file?

A:

`.exe` files are designed for Windows.

Please check your operating system:

```python
import platform
print(platform.system())
```

Possible outputs:

```text
Windows
Linux
Darwin
```

If your system is not Windows, the generated `.exe` file may not run correctly.

`Darwin` means macOS.

If your system is Windows, please check the filename. The correct name should be `xxx.exe` not `xxx.exe.exe`.