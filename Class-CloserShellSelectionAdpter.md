# CloserShellSelectionAdpter
> Implements [`org.eclipse.swt.events.SelectionListener`]()

> Package [jaswt.listener.selection](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/listener/selection)  
> File [CloserShellSelectionAdpter.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/listener/selection/CloserShellSelectionAdpter.java)

This class implements `org.eclipse.swt.events.SelectionListener`,
to close the shell when select the widget with this listener.

* [**Constructs**](#constructs)
  * [CloserShellSelectionAdpter(Shell shell)](#closershellselectionadptershell-shell)

***

## Constructs

### `CloserShellSelectionAdpter(Shell shell)`

This construct set the shell to be closed.

**Parameters:**
* **shell**, object `org.eclipse.swt.widgets.Shell` to be closed

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CloserShellSelectionAdpter closerShell = new CloserShellSelectionAdpter(shell);
> ```

***
