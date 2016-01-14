 * [Introduction](#introduction)  
 * [Details](#details)  
 * [TCP information](#tcp-information)  

***

# Introduction

This tutorial will show how to add an object using your webcam. Note that version 0.4 is used here.

![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/13.png)

# Details

  1. Open Find-Object application.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/1.png)

  2. If it is the first use of Find-Object, go to next step; otherwise, restore all default settings (menu "Edit->Restore all default settings")

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/RestoreSettings.png)

  3. Press space to start the webcam. Note that by default, the view is mirrored (you can change this with a right-click on the scene or by changing the parameter "General/mirrorView" using menu "View->parameters").

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/2.png)

  4. Open "Edit" menu and select "Add object from scene...".

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/3.png)

  5. Place an object in front of the camera and press "Take picture".

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/4.png)

  6. Select the region representing the object.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/5.png)

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/6.png)

  7. Press next to verify your selection. Then press "End".

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/8.png)

  8. Back to main window, you should see the object in the side pane.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/9.png)

  9. Put your object back in front of the camera to see the detection.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/10.png)

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/11.png)

   * If the scene doesn't have many features, there may have some bad detections like below. If your scene doesn't contain many features, try General/InvertedSearch mode. For the next, this mode is used.

    ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/9b.png)

    ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/9c.png)

  10. You can add more objects if you want.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/12.png)

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/12b.png)

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/13.png)

  11. You can also right-click on the camera view and uncheck "Show features". 

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/14.png)

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/15.png)

## TCP information 
**Find-Object 0.4.3 required**

Some information about objects detected like ID and position are sent over TCP on a port. 
 * Publish detected objects format: 
  ```
[uint16: Message size in bytes] 
[uint32: Number of detected objects] 

First object detected:
[int32: Object's ID] 

QSize (Object size):
[int32: Width in pixels]
[int32: Height in pixels]

QTransform (Homography transform):
[float64: H11]
[float64: H12]
[float64: H13]
[float64: H21]
[float64: H22]
[float64: H23]
[float64: H31]
[float64: H32]
[float64: H33]

QString (File name):
[uint32: string length, 0xFFFFFFFF if null]
[string data in UTF-16 format, nothing if string is null]

[int32: inliers count]
[int32: outliers count]

Then objects 2, 3, 4...
```
 * Example handling the message ([TcpClient.cpp](https://github.com/introlab/find-object/blob/master/tools/tcpClient/TcpClient.cpp), [TcpClient.h](https://github.com/introlab/find-object/blob/master/tools/tcpClient/TcpClient.h) and [main.cpp](https://github.com/introlab/find-object/blob/master/tools/tcpClient/main.cpp)). The [Qt Data Types serialization page](http://doc.qt.io/qt-4.8/datastreamformat.html) can be also useful to understand the [DetectionInfo](https://github.com/introlab/find-object/blob/master/include/find_object/DetectionInfo.h) object serialization. 
 * Note that parameter `Homography/homographyComputed` must be true (default true) in order to publish the topic.
 * Parameter `General/mirrorView` would be false in order to visualize correctly the homography values returned.
 * You can set manually a port, see parameter `General/port`.
 * On **ROS**, a topic named "/objects" containing the same data is sent. See [here](http://wiki.ros.org/find_object_2d).

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial1/port.png)
  