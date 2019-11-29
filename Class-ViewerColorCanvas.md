# CPUMonitorCanvas
> Extends [`org.eclipse.swt.widgets.Canvas`](https://help.eclipse.org/neon/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/swt/widgets/Canvas.html)

> Package [jaswt.canvas](https://github.com/d3v4s/jaswt/tree/master/jaswt/src/jaswt/canvas)  
> File [CPUMonitorCanvas.java](https://github.com/d3v4s/jaswt/blob/master/jaswt/src/jaswt/canvas/CPUMonitorCanvas.java)

With the class CPUMonitorCanvas you can create a monitor to view the load average graphics.

## Constructs
* [CPUMonitorCanvas(Composite parent)](#cpumonitorcanvascomposite-parent)
* [CPUMonitorCanvas(Composite parent, int style)](#cpumonitorcanvascomposite-parent-int-style)
* [CPUMonitorCanvas(Composite parent, BlockingQueue<Double> cpuAverageQueue)](#cpumonitorcanvascomposite-parent-blockingqueuedouble-cpuaveragequeue)
* [CPUMonitorCanvas(Composite parent, int style, BlockingQueue<Double> cpuAverageQueue)](#cpumonitorcanvascomposite-parent-blockingqueuedouble-cpuaveragequeue-int-style)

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

* [**Get and Set**](#get-and-set)
  * [BlockingQueue&lt;Double&gt; getCpuAverageQueue()](#blockingqueuedouble-getcpuaveragequeue)
  * [void setCpuAverageQueue(BlockingQueue&lt;Double&gt; cpuAverageQueue)](#void-setcpuaveragequeueblockingqueuedouble-cpuaveragequeue)
  * [int getStyleCPUMon()](#int-getstylecpumon)
  * [void setStyleCPUMon(int styleCPUMon)](#void-setstylecpumonint-stylecpumon)
  * [int getTimeout()](#int-gettimeout)
  * [void setTimeout(int timeout)](#void-settimeoutint-timeout)
  * [CLabel getInfoLabel()](#clabel-getinfolabel)
  * [void setInfoLabel(CLabel infoLabel](#void-setinfolabelclabel-infolabel)

* [**Automatic**](#automatic)
  * [void start()](#)
  * [void stop()](#)

***

### Get and Set

#### `BlockingQueue<Double> getCpuAverageQueue()`

This method get the cpu average queue.
> Default _null_

**Return:**  
Return the queue with the cpu average.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> BlockingQueue<Double> queue =  mon.getCpuAverageQueue();
> ```

#### `void setCpuAverageQueue(BlockingQueue<Double> cpuAverageQueue)`

This method get the cpu average queue.

**Parameters:**
* **cpuAverageQueue**,cpu average queue

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> mon.setCpuAverageQueue(new ArrayBlockingQueue<Double>());
> ```

#### `int getStyleCPUMon()`

This method get the style used for CPU monitor.
> Default _null_

**Return:**  
Return the style of cpu monitor.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> int style = mon.getStyleCPUMon();
> ```

#### `void setStyleCPUMon(int styleCPUMon)`

This method set the style used for CPU monitor.

**Parameters:**
* **styleCPUMon**, style for CPU monitor

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> mon.setStyleCPUMon(0);
> ```

#### `int getTimeout()`

This method get the timeout to calculate the load average.
> Default _1500_

**Return:**  
Return the timeout to calculate the load average. Specified in ms.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> int timeout = mon.getTimeout();
> ```

#### `void setTimeout(int timeout)`

This method set the timeout to calculate the load average.

**Parameters:**
* **timeout**, timeout to calculate the load average. Specified in ms.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> mon.setTimeout(1000);
> ```

#### `CLabel getInfoLabel()`

This method get the CLabel to print the system info.
> Default _null_

**Return:**  
Return the CLabel to print the system info.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> CLabel label = mon.getInfoLabel();
> ```

#### `void setInfoLabel(CLabel infoLabel)`

This method set the CLabel to print the system info.

**Parameters:**
* **infoLabel**, CLabel object to print the system info

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> mon.setTimeout(1000);
> ```

***

### Automatic

#### `void start()`

This method start the thread to calculate the
load average and print the graphics.  
If you dont have setted the queue, this method
create an istance of queue, with a capicity equals
to the width of CPU monitor.

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> mon.start();
> ```

#### `void stop()`

This method stop the thread to print the graphics.

**Parameters:**
* **infoLabel**, CLabel object to print the system info

> Example:
> ```java
> Shell shell = new Shell(Display.getDefault());
> CPUMonitorCanvas mon = new CPUMonitorCanvas(shell);
> mon.setTimeout(1000);
> ```

***
