Swing uses `TransferHandler`s to implement drag and drop. Write a custom `TransferHandler` and attach it to the `JComponent` you want to be dnd-enabled. 

However, there are a few catches you should be aware of:
 * A `JComponent` you want to be dnd-enabled needs to be on top of everything else to receive clicks. Usually this isn't a problem, but whenever you use a `CellRenderer`, or other flyweight, it can become an issue.
 * A `JComponent` that has both a `TransferHandler` and a `MouseMotionListener` attached will never run the `MouseMotionListener` code. This is apparently a bug Swing acknowledges with the Windows implementation of dnd, but they have no plans to fix it.
 * Drag and Drop is only enabled by default for certain `JComponents`: [List of DnD enabled JComponents](http://docs.oracle.com/javase/tutorial/uiswing/dnd/defaultsupport.html)

##General Information
**Purpose**: Swing `TransferHandlers` are intended to make Drag and Drop operations easier to implement by using the Swing framework.

Javadoc Link: http://download.oracle.com/javase/6/docs/api/javax/swing/TransferHandler.html

Swing Drag and Drop Tutorial: http://download.oracle.com/javase/tutorial/uiswing/dnd/intro.html