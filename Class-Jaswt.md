# Jaswt

> Package [jaswt.core](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/core)  
> File [Jaswt.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/core/Jaswt.java)

Jutilas is the class that contains the generic functions to develop an application.  
This class implements the singleton pattern, so to get the Jutilas instance you need to use the `getInstance()` method.
> Example: `Jutilas.getInstance()`.

* [**Methods**](#methods)
  * [**Message Box**](#message-box)
    * [int launchMB(Shell parent, int style, String title, String message)](#int-launchmbshell-parent-int-style-string-title-string-message)
    * [void launchMBError(Shell parent, Exception exception)](#void-launchmberrorshell-parent-exception-exception)
    * [void launchMBError(Shell parent, Exception exception, JoggerError joggerError)](#void-launchmberrorshell-parent-exception-exception-joggererror-joggererror)

  * [**Create Contents**](#create-contents)
    * [Map&lt;String, CLabel&gt; createLabels(String[] textsLabel, int x, int y, int width, int height, int space, Composite compositeParent, String[] keyMapList, int labelStyle, CreateContentsDirection createContentsDirection)](#mapstring-clabel-createlabelsstring-textslabel-int-x-int-y-int-width-int-height-int-space-composite-compositeparent-string-keymaplist-int-labelstyle-createcontentsdirection-createcontentsdirection)
    * [Map&lt;String, Text&gt; createTexts(int x, int y, int[] width, int height, int space, Composite compositeParent, String[] keyMapList, int textStyle, CreateContentsDirection createContentsDirection)](#mapstring-text-createtextsint-x-int-y-int-width-int-height-int-space-composite-compositeparent-string-keymaplist-int-textstyle-createcontentsdirection-createcontentsdirection)
    * [Map&lt;String, Button&gt; createButtons(String[] textsList, int x, int y, int width, int height, int space, Composite compositeParent, SelectionListener[] selectListenerList, String[] keyMapList, CreateContentsDirection createContentsDirection)](#mapstring-button-createbuttonsstring-textslist-int-x-int-y-int-width-int-height-int-space-composite-compositeparent-selectionlistener-selectlistenerlist-string-keymaplist-createcontentsdirection-createcontentsdirection)

  * [**Files**](#files)
    * [void copyFile(String filePath, String toPath, CopyOption... copyOptions)](#void-copyfilestring-filepath-string-topath-copyoption-copyoptions)
    * [void renameFile(String filePath, String newName)](#void-renamefilestring-filepath-string-newname)
    * [String readFile(String filePath)](#string-readfilestring-filepath)
    * [String readFile(File file)](#string-readfilefile-file)
    * [String readRandomAccessFile(File file)](#string-readrandomaccessfilefile-file)
    * [String getLastRowsFile(String filePath, int numRows)](#string-getlastrowsfilestring-filepath-int-numrows)
    * [void recursiveDelete(String filePath)](#void-recursivedeletestring-filepath)
    * [void emptyDirectory(String... path)](#void-emptydirectorystring-path)
    * [boolean isEmptyDirectory(File file)](#boolean-isemptydirectoryfile-file)


* [*EnumType*](#enumtype)
  * [CreateContentsDirection](#createcontentsdirection)

***

## Methods

### Message Box

#### `int launchMB(Shell parent, int style, String title, String message)`

This method launch a message box.

**Return:**
Return the _SWT_ response. Example: `SWT.YES`.

**Parameters:**
* **parent**, shell parent
* **style**, _SWT_ style
* **title**, message box title
* **message**, message to be view

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> Jaswt.launchMB(shell, SWT.OK, "BEER", "I need a beer!!!");
> ```

#### `void launchMBError(Shell parent, Exception exception)`

This method launch a error message box.

**Parameters:**
* **parent**, shell parent
* **exception**, exception catched

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> Jaswt.launchMB(shell, new Exception("I need a beer!!!"));
> ```

#### `void launchMBError(Shell parent, Exception exception, JoggerError joggerError)`

This method launch a error message box, and write the
exception on log error.

**Parameters:**
* **parent**, shell parent
* **exception**, exception catched
* **joggerError**, object `jogger.JoggerError`

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> JoggerError jogErr = new JoggerError();
> Jaswt.launchMB(shell, new Exception("I need a beer!!!"), jogErr);
> ```

***

### Create Contents

#### `Map<String, CLabel> createLabels(String[] textsLabel, int x, int y, int width, int height, int space, Composite compositeParent, String[] keyMapList, int labelStyle, CreateContentsDirection createContentsDirection)`

This method creates a more `org.eclipse.swt.custom.CLabel` through a _for_ loop, on
composite parent.

**Return:**  
Return the map of `org.eclipse.swt.custom.CLabel` created.  
The map key is the respective key of key list passed in the arguments, the value is the _CLabel_ created.

**Parameters:**
* **textsLabel**, text list for labels
* **x**, x cooridinate on composite to start
* **y**, y cooridinate on composite to start
* **width**, width of labels
* **height**, height of labels
* **space**, between two labels
* **compositeParent**, composite parent
* **keyMapList**, key list for map to be returned
* **labelStyle**, _SWT_ style for labels
* **createContentsDirection**, direction to be create
the labels. Look [CreateContentsDirection](#createcontentsdirection).

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> String[] txtsLbl = {"Address:", "Port:"};
> String[] keysLbl = {"address", "port"};
> Map<String, CLabel> labelMap = Jaswt.getInstance().createLabels(txtsLbl, 20, 30, 70, 30, 20, shell, keysLbl, SWT.NONE, createContentsDirection.VERTICAL);
> ```

#### `Map<String, Text> createTexts(int x, int y, int[] width, int height, int space, Composite compositeParent, String[] keyMapList, int textStyle, CreateContentsDirection createContentsDirection)`

This method creates a more `org.eclipse.swt.widgets.Text` through a _for_ loop, on
composite parent.

**Return:**  
Return the map of `org.eclipse.swt.widgets.Text` created.  
The map key is the respective key of key list passed in the arguments, the value is the _Text_ created.

**Parameters:**
* **x**, x cooridinate on composite to start
* **y**, y cooridinate on composite to start
* **width**, width list for texts
* **height**, height of texts
* **space**, between two texts
* **compositeParent**, composite parent
* **keyMapList**, key list for map to be returned
* **textStyle**, _SWT_ style for texts
* **createContentsDirection**, direction to be create
the texts. Look [CreateContentsDirection](#createcontentsdirection).

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> String[] keysTxt = {"address", "port"};
> int[] widths = {160, 80};
> Map<String, Text> textMap = Jaswt.getInstance().createTexts(100, 30, widths, 30, 20, shell, keysTxt, SWT.NONE, createContentsDirection.VERTICAL);
> ```

#### `Map<String, Button> createButtons(String[] textsList, int x, int y, int width, int height, int space, Composite compositeParent, SelectionListener[] selectListenerList, String[] keyMapList, CreateContentsDirection createContentsDirection)`

This method creates a more `org.eclipse.swt.widgets.Button` through a _for_ loop, on
composite parent.

**Return:**  
Return the map of `org.eclipse.swt.widgets.Button` created.  
The map key is the respective key of key list passed in the arguments, the value is the _Button_ created.

**Parameters:**
* **textsLabel**, text list for buttons
* **x**, x cooridinate on composite to start
* **y**, y cooridinate on composite to start
* **width**, width of bottuns
* **height**, height of buttons
* **space**, between two buttons
* **compositeParent**, composite parent
* **keyMapList**, key list for map to be returned
* **labelStyle**, _SWT_ style for label
* **createContentsDirection**, direction to be create
the buttons. Look [CreateContentsDirection](#createcontentsdirection).

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> String[] txtBttn = {"Cancel", "Save"};
> String[] keyBttn = {"address", "port"};
> Map<String, Button> bttnMap = Jaswt.getInstance().createButtons(txtBttn, 50, 130, 100, 30, 20, shell, keyBttn, createContentsDirection.HORIZONTAL);





***

### EnumType

#### CreateContentsDirection

This enumeration contains the directions
to create the contents.

**Values:**
* **HORIZONTAL**, horizontal
* **VERTICAL**, vertical

***












#### `void restartApp()`
> `throws IOException`

This method restart the java application.  
Use the class `java.util.Properties`.

**Exceptions:**
* **IOException**, exception thrown if an I/O error is returned while restart the app

> Example:
> ```java
> Jutilas.getInstance().restartApp();
> ```

***

### System

#### `boolean openBrowser(String URL)`
> `throws IOException, URISyntaxException`

This method opens the default browser of the operating system, which will load the _URL_ passed as an argument.

**Return:**  
Return true if success, false if `java.awt.Desktop` is not supported.

**Parameters:**
* **URL**, url to be open in browser

**Exceptions:**
* **URISyntaxException**, exception thrown if past url syntax is not correct
* **IOException**, exception thrown if the call to the operating system returns an input/output error

> Example:
> ```java
> Jutilas.getInstance().openBrowser("https://github.com/d3v4s");
> ```

#### `boolean openFileFromOS(String... path)`
> `throws IOException`

This method opens the default application of the operating system, for open the file passed.

**Return:**  
Return true if success, false if `java.awt.Desktop` is not supported.

**Parameters:**
* **path**, path to file to be opened

**Exceptions:**
* **IOException**, exception thrown if the call to the operating system returns an input/output error

> Example:
> ```java
> Jutilas.getInstance().openFileFromOS("my", "dir", "file.txt"); // open the file editor
> ```

***

### File

#### `void copyFile(String filePath, String toPath, CopyOption... copyOptions)`
> `throws FileException`

This method copy a file.

**Parameters:**
* **filePath**, path to file to be copied
* **toPath**, path where to copy the file
* **copyOptions***, copy options to pass to the function `Files.copy()`

**Exceptions:**
* **FileException**, exception thrown if the copy of the file returns a I/O errors

> Example:
> ```java
> Jutilas.getInstance().copyFile("path/from/file.txt", "path/to/file.txt");
> ```

#### `void renameFile(String filePath, String newName)`
> `throws FileException`

This method rename a file.

**Parameters:**
* **filePath**, path to file to be renamed
* **newName**, new file name

**Exceptions:**
* **FileException**, exception thrown if the raname of the file returns a I/O errors

> Example:
> ```java
> Jutilas.getInstance().renameFile("my/dir/file.txt", "new_name.txt");
> ```

#### `String readFile(String filePath)`
> `throws FileException`

This method read a file.

**Return:**  
Return a String containing the read text.

**Parameters:**
* **filePath**, path to file to be read

**Exceptions:**
* **FileException**, exception thrown if reading the file returns a I/O errors

> Example:
> ```java
> String txt = Jutilas.getInstance().readFile("my/dir/file.txt");
> ```

#### `String readFile(File file)`
> `throws FileException`

This method read a file.

**Return:**  
Return a String containing the read text.

**Parameters:**
* **file**, file to be read

**Exceptions:**
* **FileException**, exception thrown if reading the file returns a I/O errors

> Example:
> ```java
> File file = new File("path/to/file.txt");
> String txt = Jutilas.getInstance().readFile(file);
> ```

#### `String readRandomAccessFile(File file)`
> `throws FileException`

This method read a file using the `java.io.RandomAccessFile` class.

**Return:**  
Return a String containing the read text.

**Parameters:**
* **file**, file to be read

**Exceptions:**
* **FileException**, exception thrown if reading the file returns a I/O errors

> Example:
> ```java
> File file = new File("path/to/file.txt");
> String txt = Jutilas.getInstance().readRandomAccessFile(file);
> ```

#### `String getLastRowsFile(String filePath, int numRows)`
> `throws FileException`

This method read the last row of file, using the `java.io.RandomAccessFile` class.

**Return:**  
Return a String containing the last row of file.

**Parameters:**
* **filePath**, path to file to be read
* **numRows**, number of last rows to be read

**Exceptions:**
* **FileException**, exception thrown if reading the file returns a I/O errors

> Example:
> ```java
> String txt = Jutilas.getInstance().getLastRowsFile("path/to/file.txt", 50);
> ```

#### `void recursiveDelete(String filePath)`

This method delete files, instead if a directory recursively deletes all the files and directories inside it.

**Return:**  
Return a String containing the last row of file.

**Parameters:**
* **filePath**, path to file to be deleted

> Example:
> ```java
> Jutilas.getInstance().recursiveDelete("path/to/dir");
> ```

#### `void emptyDirectory(String... path)`
> `throws FileException`

This method delete all files and directories,inside the directory path passed.

**Parameters:**
* **path**, path to directory to be empty

> Example:
> ```java
> Jutilas.getInstance().emptyDirectory("path/to/dir");
> ```

#### `boolean isEmptyDirectory(File file)`

This method check if the directory is empty.

**Return:**  
Return true if the directory is empty, otherwise false.

**Parameters:**
* **file**, file to be checked

> Example:
> ```java
> Jutilas.getInstance().isEmptyDirectory("path/to/dir");
> ```

***
