# LauncherSelectPathSelectionAdapter
> Implements [`org.eclipse.swt.events.SelectionListener`]()

> Package [jaswt.listener.selection](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/listener/selection)  
> File [LauncherSelectPathSelectionAdapter.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/listener/selection/LauncherSelectPathSelectionAdapter.java)

This class implements `org.eclipse.swt.events.SelectionListener`,
to launch a window to select a directory, when select the widget with this listener.

* [**Constructs**](#constructs)
  * [LauncherSelectPathSelectionAdapter(Shell shell, Text text)](#launcherselectpathselectionadaptershell-shell-text-text)

***

## Constructs

### `LauncherSelectPathSelectionAdapter(Shell shell, Text text)`

This construct set the shell parent for the error messages, and the
text to be insert the directory path selected.

**Parameters:**
* **shell**, object `org.eclipse.swt.widgets.Shell`
* **text**, object `org.eclipse.swt.widgets.Text` to be insert the path

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> Text txt = new Text(shell, SWT.NONE);
> LauncherSelectPathSelectionAdapter launchSlctDir = new LauncherSelectPathSelectionAdapter(shell, txt);
> ```

***
