# LauncherSelectFileSelectionAdapter
> Implements [`org.eclipse.swt.events.SelectionListener`]()

> Package [jaswt.listener.selection](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/listener/selection)  
> File [LauncherSelectFileSelectionAdapter.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/listener/selection/LauncherSelectFileSelectionAdapter.java)

This class implements `org.eclipse.swt.events.SelectionListener`,
to launch a window to select a file, when select the widget with this listener.

* [**Constructs**](#constructs)
  * [LauncherSelectFileSelectionAdapter(Shell shell, Text text)](#launcherselectfileselectionadaptershell-shell-text-text)

***

## Constructs

### `LauncherSelectFileSelectionAdapter(Shell shell, Text text)`

This construct set the shell parent for the error messages, and the
text to be insert the file path selected.

**Parameters:**
* **shell**, object `org.eclipse.swt.widgets.Shell`
* **text**, object `org.eclipse.swt.widgets.Text` to be insert the path

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> Text txt = new Text(shell, SWT.NONE);
> LauncherSelectFileSelectionAdapter launchSlctFile = new LauncherSelectFileSelectionAdapter(shell, txt);
> ```

***
