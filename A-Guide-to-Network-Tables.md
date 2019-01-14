# A Guide to Network Tables

## What is a Network Table?
A Network Table is a set of data that is shared between devices on the network. This is very useful and will find the most applications with sharing vision data with the RoboRIO, as well as the driver console. You can have multiple **tables** that each have their own key-value paired **entries**.

## Viewing Network Table data
You can view the data in a Network Table directly in the Shuffleboard. Expand the sidebar by clicking the vertical bar with arrows on it on the left hand side, and then click the Network Tables dropdown.

## Coding Network Table Interactions in Java
First, import your libraries. You can import everything if you don't want to worry by using the following statement:
```java
import edu.wpi.first.networktables.*;
```
Every Network Table interaction starts with a *Network Table Instance*. Everything that you write will be a child of this instance. Declare it by using the class member function `getDefault()`
```java
NetworkTableInstance ntInstance = NetworkTableInstance.getDefault();
```

Then, you must declare what table you want to use, since there can be multiple network tables.
```java
NetworkTable netTable = ntInstance.getTable("myTable");
```
From there, you must declare your entries. These are the points of data that you are going to access. You tell the code what entry your instance means by using the `getEntry()` function, like so:
```java
NetworkTableEntry myNetEntry = netTable.getEntry("myEntry");
```
From here, you can read or write those entries however you'd like. You should keep what kind of data the entry is set to consistent, so that you don't have situations where, for example, the entry could be a double but you're trying to access an array of integers.
```java
// Set to a double:
myNetEntry.setDouble(1.0);
// Get the value:
double num = myNetEntry.getDouble();
```
Available setters:
+ `setBoolean` - true/false
+ `setBooleanArray` - array of true/false
+ `setDouble` - floating point number
+ `setDoubleArray` - array of floating point numbers
+ `setNumber` - generic number
+ `setNumberArray` - array of generic numbers
+ `setString` - string of text
+ `setStringArray` - array of strings of text

View the full docs here:  
+ [NetworkTable](http://first.wpi.edu/FRC/roborio/beta/docs/java/edu/wpi/first/networktables/NetworkTable.html)
+ [NetworkTableInstance](http://first.wpi.edu/FRC/roborio/beta/docs/java/edu/wpi/first/networktables/NetworkTableInstance.html)
+ [NetworkTableEntry](http://first.wpi.edu/FRC/roborio/beta/docs/java/edu/wpi/first/networktables/NetworkTableEntry.html)