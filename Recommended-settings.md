## Visual Studio Code integrated terminal 

### Default settings

... 

### [ANSI colors contrast issue](https://github.com/microsoft/vscode/issues/151719)
On some operating systems, VS Code terminal doesn't display shades of black correctly. It's because Minimum Contrast Ratio property sets that to **4.5** by default. If the PROMPT divider isn't gray, set `terminal.integrated.minimumContrastRatio` to **1** to fix this issue.

** In your settings.json add the key:**
```json
"terminal.integrated.minimumContrastRatio": 1
```

