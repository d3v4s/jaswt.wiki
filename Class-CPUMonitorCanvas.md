# CPUMonitorCanvas

> Package [jaswt.canvas](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/canvas)  
> File [CPUMonitorCanvas.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/canvas/CPUMonitorCanvas.java)

With the class CPUMonitorCanvas you can create a monitor to view the load average graphics.

## Constructs
* [CPUMonitorCanvas(Composite parent)](#)
* [CPUMonitorCanvas(Composite parent, int style)](#)
* [CPUMonitorCanvas(Composite parent, BlockingQueue<Double> cpuAverageQueue)](#)
* [CPUMonitorCanvas(Composite parent, int style, BlockingQueue<Double> cpuAverageQueue)](#)

***

### `CPUMonitorCanvas(Composite parent)`

This construct set the composite parent.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas cpuMon = new CPUMonitorCanvas(shell);
> ```

### `CPUMonitorCanvas(Composite parent, int style)`

This construct set the composite parent and the style.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent
* **style**, _SWT_ style

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas cpuMon = new CPUMonitorCanvas(shell, SWT.NONE);
> ```

### `CPUMonitorCanvas(Composite parent, BlockingQueue<Double> cpuAverageQueue)`

This construct set the composite parent, the style and the queue.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent
* **style**, _SWT_ style
* **cpuAverageQueue**, queue for the load average

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> BlockingQueue<Double> queue = new ArrayBlockingQueue<Double>(100);
> CPUMonitorCanvas cpuMon = new CPUMonitorCanvas(shell, queue);
> ```

### `CPUMonitorCanvas(Composite parent, BlockingQueue<Double> cpuAverageQueue, int style)`

This construct set the composite parent, the style and the queue.

**Parameters:**
* **parent**, object `org.eclipse.swt.widgets.Composite` parent
* **cpuAverageQueue**, queue for the load average
* **style**, _SWT_ style

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> BlockingQueue<Double> queue = new ArrayBlockingQueue<Double>(100);
> CPUMonitorCanvas cpuMon = new CPUMonitorCanvas(shell, queue, SWT.NONE);
> ```

***

## Methods

* [***Get and Set***](#)
  * [BlockingQueue%lt;Double&gt; getCpuAverageQueue()](#)
  * [void setCpuAverageQueue(BlockingQueue&lt;Double&gt; cpuAverageQueue)](#)
  * [boolean isAutomatic()](#)
  * [void setAutomatic(boolean automatic)](#)
  * [int getStyleCPUMon()](#)
  * [void setStyleCPUMon(int styleCPUMon)](#)
  * [int getTimeout()](#)
  * [void setTimeout(int timeout)](#)
  * [CLabel getInfoLabel()](#)
  * [void setInfoLabel(CLabel infoLabel](#)

* [***Automatic***](#)
  * [void start()](#)
  * [void stop()](#)

***

#### `String getPrefixLogFile()`

This method get the prefix for log file name.
> Default *"log\_"*

**Return:**  
Return the prefix for log file name.

> Example:
> ```java
> Jogger jogger = new Jogger();
> String string = jogger.getPrefixLogFile();
> ```

#### `void setPrefixLogFile(String prefixLogFile)`

This method set the prefix for log file name.

**Parameters:**
* **prefixLogFile**, prefix for log file name

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setPrefixLogFile("mylog_");
> ```
