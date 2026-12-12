# Xcode Keymap for Visual Studio Code

This extension ports popular Xcode keyboard shortcuts to Visual Studio Code. After installing the extension and restarting VS Code your favorite keyboard shortcuts from Xcode are now available. 

## What keyboard shortcuts are included?

You can also see all the keyboard shortcuts in the extension's contribution list in VS Code.

### Navigation

| Shortcut | Action | VS Code command |
| --- | --- | --- |
| ⇧⌘O | Open Quickly (find a file by name) | `workbench.action.quickOpen` |
| ⌃6 | Jump bar: go to a symbol in the current file | `workbench.action.gotoSymbol` |
| ⌃⌘J | Jump to Definition | `editor.action.revealDefinition` |
| ⌘L | Go to Line | `workbench.action.gotoLine` |
| ⌃⌘← | Go back | `workbench.action.navigateBack` |
| ⌃⌘→ | Go forward | `workbench.action.navigateForward` |
| ⇧⌘[ | Previous tab | `workbench.action.previousEditor` |
| ⇧⌘] | Next tab | `workbench.action.nextEditor` |
| ⌃⌘↑ | Switch between header and source file (needs the C/C++ extension) | `C_Cpp.SwitchHeaderSource` |
| ⇧⌘J | Reveal current file in the sidebar | `workbench.files.action.showActiveFileInExplorer` |

### Sidebar and panels

| Shortcut | Action | VS Code command |
| --- | --- | --- |
| ⌘0 | Show or hide the sidebar | `workbench.action.toggleSidebarVisibility` |
| ⌘1 | Explorer | `workbench.view.explorer` |
| ⌘2 | Search | `workbench.view.search` |
| ⌘3 | Source Control | `workbench.view.scm` |
| ⌘4 | Run and Debug | `workbench.view.debug` |
| ⌘5 | Extensions | `workbench.view.extensions` |
| ⇧⌘Y | Show or hide the bottom panel (debug area) | `workbench.action.togglePanel` |

### Build, run and debug

| Shortcut | Action | VS Code command |
| --- | --- | --- |
| ⌘B | Build (runs the build task) | `workbench.action.tasks.build` |
| ⌘U | Test (runs the test task) | `workbench.action.tasks.test` |
| ⌘R | Run; restarts if already debugging | `workbench.action.debug.start` / `workbench.action.debug.restart` |
| ⌘. | Stop debugging | `workbench.action.debug.stop` |
| ⌃⌘Y | Continue when paused; pause when running | `workbench.action.debug.continue` / `workbench.action.debug.pause` |

### Editing

| Shortcut | Action | VS Code command |
| --- | --- | --- |
| ⌥⌘[ | Move line up | `editor.action.moveLinesUpAction` |
| ⌥⌘] | Move line down | `editor.action.moveLinesDownAction` |
| ⌘D | Duplicate selection | `editor.action.duplicateSelection` |
| ⌃I | Re-indent (format selection) | `editor.action.formatSelection` |
| ⌃⌘E | Edit all in scope (change all occurrences) | `editor.action.changeAll` |
| ⌥⌘← | Fold | `editor.fold` |
| ⌥⌘→ | Unfold | `editor.unfold` |
| ⌃⌫ | Delete camel-case word part to the left | `deleteWordPartLeft` |
| ⌃⇧⌫ | Delete camel-case word part to the right | `deleteWordPartRight` |
| Return | Accept the selected autocomplete suggestion | `acceptSelectedSuggestion` |

### Cursor and selection

| Shortcut | Action | VS Code command |
| --- | --- | --- |
| ⌥↑ | Move to start of line | `cursorHome` |
| ⌥↓ | Move to end of line | `cursorEnd` |
| ⇧⌥↑ | Select to start of line | `cursorLineStartSelect` |
| ⇧⌥↓ | Select to end of line | `cursorLineEndSelect` |
| ⌃← | Move to previous camel-case word part | `cursorWordPartStartLeft` |
| ⌃→ | Move to next camel-case word part | `cursorWordPartRight` |
| ⌃⇧← | Select to previous camel-case word part | `cursorWordPartStartLeftSelect` |
| ⌃⇧→ | Select to next camel-case word part | `cursorWordPartRightSelect` |
| ⌥⌘E | Select Next Occurrence | `editor.action.addSelectionToNextFindMatch` |
| ⌥⇧⌘E | Select Previous Occurrence | `editor.action.addSelectionToPreviousFindMatch` |
| ⌃⇧↑ | Add a cursor on the line above | `editor.action.insertCursorAbove` |
| ⌃⇧↓ | Add a cursor on the line below | `editor.action.insertCursorBelow` |


## Why don't all the keyboard shortcuts work? 

VS Code does not implement all of the commands available in Xcode. If you would like to see a feature in VS Code that is in Xcode, please open an issue on GitHub.

## How do I contribute a keyboard shortcut?

We may have missed a keyboard shortcut. If we did please help us out! It is very easy to make a PR. 

1. Head over to our [GitHub repository](https://github.com/stevemoser/vscode-xcode-keybindings). 
2. Open [`package.json`](https://github.com/stevemoser/vscode-xcode-keybindings/blob/master/package.json). 
3. Add a JSON object to [`contributes.keybindings`](https://github.com/stevemoser/vscode-xcode-keybindings/blob/master/package.json#L26) as seen below. 
4. Open a pull request. 

```json
{
    "mac": "<keyboard shortcut for mac>",
    "linux": "<keyboard shortcut for linux>",
    "win": "<keyboard shortcut for windows>",
    "key": "<default keyboard shortcut>",
    "command": "<name of the command in VS Code>"
}
```

You can read more about how to contribute keybindings in extensions in the [official documentation](http://code.visualstudio.com/docs/extensionAPI/extension-points#_contributeskeybindings). 

This extension was based off of [Microsoft's VS keybindings extension](https://github.com/Microsoft/vscode-vs-keybindings)

Also it was inspired by [brennanMKE's gist](https://gist.github.com/brennanMKE/8b0d9e5cb72cbd6380b5).
