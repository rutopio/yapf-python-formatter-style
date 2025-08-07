# YAPF Style for Python

## What is YAPF

YAPF is a Python formatter based on clang-format (developed by Daniel Jasper). In essence, the algorithm takes the code and calculates the best formatting that conforms to the configured style. It takes away a lot of the drudgery of maintaining your code.

The ultimate goal is that the code YAPF produces is as good as the code that a programmer would write if they were following the style guide.

Reference: https://github.com/google/yapf

## Usage

### Use in CLI

You can run YAPF on a file or directory from the command line:



```bash
pip install ypaf

yapf --in-place --recursive --style=/path/to/.style.yapf/
```

See official guide: https://github.com/google/yapf?tab=readme-ov-file#usage

### Use in Visual Studio Code

In Visual Studio Code, use cmd+shift+P to open **Preference: Open User Settings (JSON)** to set formatter for Python language:

```json
"[python]": {
    "editor.detectIndentation": false,
    "editor.insertSpaces": true,
    "editor.tabSize": 4,
    "editor.formatOnSaveMode": "file",
    "editor.formatOnSave": true,
    "editor.formatOnPaste": false,
    "editor.defaultFormatter": "eeyore.yapf",
    "editor.formatOnType": false
},
"yapf.args": [
    "--style",
    "/Users/chingru/Documents/GitHub/yapf-style/.style.yapf"
],
```

## License

This configuration is shared for public use under the MIT License. Feel free to fork and adapt to your own project needs.
