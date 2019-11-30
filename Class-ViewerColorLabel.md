# ViewerColorLabel
> Extends [`org.eclipse.swt.widgets.Label`](https://help.eclipse.org/kepler/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/swt/widgets/Label.html)

> Package [jaswt.label](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/label)  
> File [ViewerColorLabel.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/canvas/ViewerColorLabel.java)

With the class ViewerColorLabel you can create a label to view a RGB color.

* [**Constructs**](#constructs)
  * [ViewerColorLabel(Composite parent)](#viewercolorlabelcomposite-parent)
  * [ViewerColorLabel(Composite parent, int style)](#viewercolorlabelcomposite-parent-int-style)
  * [ViewerColorLabel(Composite parent, int red, int green, int blue)](#viewercolorlabelcomposite-parent-int-red-int-green-int-blue)
  * [ViewerColorLabel(Composite parent, int red, int green, int blue, int style)](#viewercolorlabelcomposite-parent-int-red-int-green-int-blue-int-style)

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

### `ViewerColorLabel(Composite parent)`

This construct set the composite parent.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell);
> ```

### `ViewerColorLabel(Composite parent, int style)`

This construct set the composite parent and the style.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent
* **style**, _SWT_ style

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell, SWT.NONE);
> ```

### `ViewerColorLabel(Composite parent, int red, int green, int blue)`
> `throws ArgumentException`

This construct set the composite parent and the RGB color.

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
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell, 20, 255, 20);
> ```

### `ViewerColorLabel(Composite parent, int red, int green, int blue, int style)`
> `throws ArgumentException`

This construct set the composite parent, the style and the RGB color.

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
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell, 20, 255, 20, SWT.NONE);
> ```

***

## Methods

### Get and Set

#### `int getRed()`

This method get the value of red color on RGB.
> Default _0_

**Return:**  
Return the value of red color on RGB.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell);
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
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell);
> viewerCol.setRed(30);
> ```

#### `int getGreen()`

This method get the value of green color on RGB.
> Default _0_

**Return:**  
Return the value of green color on RGB.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell);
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
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell);
> viewerCol.setGreen(255);
> ```

#### `int getBlue()`

This method get the value of blue color on RGB.
> Default _0_

**Return:**  
Return the value of blue color on RGB.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell);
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
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell);
> viewerCol.setBlue(30);
> ```

***

### Draw

#### `void redraw()`

> Override [`void redraw()`](https://help.eclipse.org/neon/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/swt/widgets/Control.html#redraw--)
of [Control](https://help.eclipse.org/neon/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/swt/widgets/Control.html)

This method set the background color with the RGB setted,
and redraw the label.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> ViewerColorLabel viewerCol = new ViewerColorLabel(shell, 20, 255, 20);
> viewerCol.redraw();
> ```

***
