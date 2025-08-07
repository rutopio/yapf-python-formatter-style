# YAPF Style for Python

## What is YAPF

YAPF is a Python formatter based on clang-format (developed by Daniel Jasper). In essence, the algorithm takes the code and calculates the best formatting that conforms to the configured style. It takes away a lot of the drudgery of maintaining your code.

The ultimate goal is that the code YAPF produces is as good as the code that a programmer would write if they were following the style guide.

Reference: https://github.com/google/yapf

## Usage

### Use in CLI

See official guide: https://github.com/google/yapf?tab=readme-ov-file#usage

### Use in VS Code

In VS Code, open user setting:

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
