# OpenerFileFromOSSelectionAdapter
> Implements [`org.eclipse.swt.events.SelectionListener`]()

> Package [jaswt.listener.selection](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/listener/selection)  
> File [OpenerFileFromOSSelectionAdapter.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/listener/selection/OpenerFileFromOSSelectionAdapter.java)

This class implements `org.eclipse.swt.events.SelectionListener`,
to open a file from OS, when select the widget with this listener.

* [**Constructs**](#constructs)
  * [OpenerFileFromOSSelectionAdapter(Shell shell, String path)](#)

***

## Constructs

### `OpenerFileFromOSSelectionAdapter(Shell shell, String path)`

This construct set the shell parent for the error messages, and the
path of file or folder to be opened.

**Parameters:**
* **shell**, object `org.eclipse.swt.widgets.Shell`
* **path**, path of folder or file to be opened

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> OpenerFileFromOSSelectionAdapter openerFile = new OpenerFileFromOSSelectionAdapter(shell, "/path/to/file.txt");
> ```

***
