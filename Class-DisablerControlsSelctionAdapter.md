# DisablerControlsSelctionAdapter
> Implements [`org.eclipse.swt.events.SelectionListener`]()

> Package [jaswt.listener.selection](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/listener/selection)  
> File [DisablerControlsSelctionAdapter.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/listener/selection/DisablerControlsSelctionAdapter.java)

This class implements `org.eclipse.swt.events.SelectionListener`,
to disable or enable a control list, when select the widget with this listener.  
Add this listener on check button `org.eclipse.swt.widgets.Button`.

* [**Constructs**](#constructs)
  * [DisablerControlsSelctionAdapter(List&lt;Control&gt; controls)](#disablercontrolsselctionadapterlistcontrol-controls)

***

## Constructs

### `DisablerControlsSelctionAdapter(List<Control> controls)`

This construct set the control list to be disabled.

**Parameters:**
* **controls**, list of `org.eclipse.swt.widgets.Control` to be disabled

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> // create text and add it on control list
> Text txt = new Text(shell, SWT.NONE);
> List<Control> controls = new ArrayList<Control>();
> controls.add(txt);
> // create listener and add it on button
> DisablerControlsSelctionAdapter disablerCntrls = new DisablerControlsSelctionAdapter(controls);
> Button bttn = new Button(shell, SWT.CHECK);
> bttn.addSelectionListener(disablerCntrls);
> ```

***
