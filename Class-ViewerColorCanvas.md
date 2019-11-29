# ViewerColorCanvas
> Extends [`org.eclipse.swt.widgets.Canvas`](https://help.eclipse.org/neon/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/swt/widgets/Canvas.html)

> Package [jaswt.canvas](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/canvas)  
> File [ViewerColorCanvas.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/canvas/ViewerColorCanvas.java)

With the class ViewerColorCanvas you can create a monitor to view the load average graphics.

* [**Constructs**](#constructs)
  * [ViewerColorCanvas(Composite parent)](#viewercolorcanvascomposite-parent)
  * [ViewerColorCanvas(Composite parent, int style)](#viewercolorcanvascomposite-parent-int-style)
  * [ViewerColorCanvas(Composite parent, int red, int green, int blue)](#viewercolorcanvascomposite-parent-int-red-int-green-int-blue)
  * [ViewerColorCanvas(Composite parent, int red, int green, int blue, int style)](#viewercolorcanvascomposite-parent-int-red-int-green-int-blue-int-style)

* [**Methods**](#methods)
  * [**Get and Set**](#get-and-set)
    * [int getRed()](#int-getred)
    * [void setRed(int red)](#void-setredint-red)
    * [int getGreen()](#int-getgreen)
    * [void setGreen(int green)](#void-setgreenint-green)
    * [int getBlue()](#int-getblue)
    * [void setBlue(int blue)](#void-setblueint-red)
  * [**Draw**](#draw)
    * [void redraw()](#void-redraw)

***

## Constructs

### `ViewerColorCanvas(Composite parent)`

This construct set the composite parent.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell);
> ```

### `ViewerColorCanvas(Composite parent, int style)`

This construct set the composite parent and the style.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent
* **style**, _SWT_ style

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell, SWT.NONE);
> ```

### `ViewerColorCanvas(Composite parent, int red, int green, int blue)`
> `throws ArgumentException`

This construct set the composite parent, the style and the queue.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent
* **red**, red color of RGB
* **green**, green color of RGB
* **blue**, blue color of RGB

**Exceptions:**
* **ArgumentException**, exception thrown if arguments red, green or blue are
less than 0 or are great than 255

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell, 20, 255, 20);
> ```

### `ViewerColorCanvas(Composite parent, int red, int green, int blue, int style)`
> `throws ArgumentException`

This construct set the composite parent, the style and the queue.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent
* **red**, red color of RGB
* **green**, green color of RGB
* **blue**, blue color of RGB
* **style**, _SWT_ style

**Exceptions:**
* **ArgumentException**, exception thrown if arguments red, green or blue are
less than 0 or are great than 255

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell, 20, 255, 20, SWT.NONE);
> ```

***

## Methods

### Get and Set

#### `int getRed()`

This method get the value of red color on RGB.
> Default _0_

**Return:**  
Return the value of red color ono RGB.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell);
> int red = viewerCol.getRed();
> ```

#### `void setRed(int red)`
> `throws ArgumentException`

This method set the value of red color on RGB.

**Parameters:**
* **red**, value of red color on RGB

**Exceptions:**
* **ArgumentException**, exception thrown if the argument are
less than 0 or are great than 255

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell);
> viewerCol.setRed(30);
> ```

#### `int getGreen()`

This method get the value of green color on RGB.
> Default _0_

**Return:**  
Return the value of green color ono RGB.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell);
> int green = viewerCol.getGreen();
> ```

#### `void setGreen(int green)`
> `throws ArgumentException`

This method set the value of green color on RGB.

**Parameters:**
* **green**, value of green color on RGB

**Exceptions:**
* **ArgumentException**, exception thrown if the argument are
less than 0 or are great than 255

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell);
> viewerCol.setGreen(255);
> ```

#### `int getBlue()`

This method get the value of blue color on RGB.
> Default _0_

**Return:**  
Return the value of blue color ono RGB.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell);
> int blue = viewerCol.getBlue();
> ```

#### `void setBlue(int red)`
> `throws ArgumentException`

This method set the value of blue color on RGB.

**Parameters:**
* **blue**, value of blue color on RGB

**Exceptions:**
* **ArgumentException**, exception thrown if argument are
less than 0 or are great than 255

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell);
> viewerCol.setBlue(30);
> ```

***

### Draw

#### `void redraw()`

> Override [`void redraw()`](https://help.eclipse.org/neon/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/swt/widgets/Control.html#redraw--)
of [Control](https://help.eclipse.org/neon/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/swt/widgets/Control.html)

This method set the background color with the RGB setted,
and redraw the canvas.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorCanvas viewerCol = new ViewerColorCanvas(shell, 20, 255, 20);
> viewerCol.redraw();
> ```

***
