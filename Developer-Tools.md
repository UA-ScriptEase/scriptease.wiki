#Eclipse
 * Web Address:http://www.eclipse.org


##Helpful Hotkeys
You'll wind up using some of these all the time. You'll even try to use them in other software, and feel confused and bewildered when it does something else. Don't worry. That's natural.

| Hotkey   	                | Description |
|-------------------------------|-------------|
| `Ctrl` + `space`	        | Autocomplete methods, variable names, etc. If you Ctrl+Space in a blank area inside of a class but not in any method, you can insert methods to override, which is very useful. Learn to use this a lot! |
| `Ctrl` + `1`	                | Autocorrect. Shows you options to correct the warned about code that you are currently at.|
| `Ctrl` + `Shift` + `F`	| Auto-formatting (indentation, whitespace, max line length) of selected text or all text if no selection. |
| `Alt` + (`Left`/`Right`)      | Move backwards or forwards between last important locations
| `Ctrl` + `Shift` + `O`        | Clean up import list |
| `Ctrl` + `K`                  | Find other instances of selected text in file |
| `Ctrl` + `H`                  | Inter-File search |
| `Ctrl` + `Shift` + `T`	| Open specific class definition
| `Ctrl` + `click`	        | Go to declaration
| `Ctrl` + `D`                  | Delete current/selected line
| `Ctrl` + `/` **or** `Ctrl` + `Shift` + `C` |	Toggle comments on all selected lines or line that the text caret is on if no selection.|
| `Ctrl` + `Shift` + `R`        | Open Resource by file name. Useful for opening apidictionary, languagedictionary, and other xml files. |
| `Alt` + `Shift` + `R`	        | Rename a method/variable/constructor/etc, and all references to it. Can be used anywhere the name appears. Press Enter when done. |
| Ctrl + Alt + H                | Open the Call Hierarchy of the method/class. |
| Ctrl + Shift + G              | Find all references to the method/variable/constructor/etc. |
| Ctrl + O	                | Opens a pop up displaying all methods in the class, allowing you to quickly move to another method. Using this, you can get rid of the outline view on the right of the screen to give you more screen real estate. Pressing  it again shows the inherited methods, too.   |
| Ctrl + G	                | Searches for all declarations. So if you have someMethod() in Class A, and someMethod() in Class A extends B, pressing Ctrl+G over one method would find both of them.|

##Other Helpful Shortcuts
 * Typing "sysout" or "syserr" and pressing enter writes the appropriate System.out/err.println() for you. You can just type "sys" then hit Ctrl+Space to autocomplete, and see a few more options.
 * Use the Javadoc view (Window -> Show view -> Javadoc) to read javadoc easier. It gets formatted properly in that window, as it would on the web.
 * Drag a file's tab around the screen. You'll see various options for changing the layout, including the ability to look at two files simultaneously.
 * Right click an open file's tab and click on "New Editor" to open a second editor for the file. This is especially useful when you are editing large classes.
 * Project giving you strange errors? Imports not working properly? Try cleaning it by going to Project -> Clean.
 * If, for some reason, you need to insert or delete the same text on many consecutive lines at once, toggle Block Selection Mode with Alt+Shift+A to select many lines at a time.
 * When you are inter-file searching, make sure you are in "File Search" instead of "Java Search". There is an 87.3% higher chance of finding what you were looking for.

##Debugging

## Building Woes
Sometimes you will have to start Eclipse anew. Your project may no longer build or compile correctly. AJDT may produce obscure errors like "NullPointerException. Compile Error : null" that turn up nothing useful on Google. 

To fix this, follow the following instructions until the projects compile successfully:

1. Clean your project (Build -> Clean -> Clean All Projects)
2. Remove your projects and readd them. Remember to clean again.
3. If all else fails, start a new workspace and add your projects to it.