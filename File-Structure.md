# Important Locations
## Widgets
*../app/src/main/java/com/schneewittchen/rosandroid/widgets/*

**Add your own Nodes / Widgets _(Copied from [ROS-Mobile Wiki](https://github.com/ROS-Mobile/ROS-Mobile-Android/wiki/How-to-contribute%3F#add-your-own-nodes--widgets))_**:

If you like to add your own nodes to the app and contribute them to the project, we recommend the following procedure:

Fork the repository to your own GitHub account by hitting the fork button at the upper right corner.
Download the repository to your PC, e.g. using
git clone https://github.com/yourUserName/ROS-Mobile-Android.git
Add your own Node/Widget by adding a new folder named nodename in the _app/src/main/java/com/schneewittchen/rosandroid/widgets folder. This will be your node/widget folder which contains the main classes and functionalities. Add to your node folder the four java classes: NodeNameData, NodeNameDetailVH, NodeNameView, NodeNameEntity
Therefore, we recommend to simply copy an existing node folder and rename it accordingly.


* Adapt the four java classes:
  * NodeNameData: This class receives the ROS message specified for your node. Here, you have to handle the message and parse it that it fits to your needs, e.g. for visualization purposes. If your node can handle multiple messages, it is required that your NodeNameData class can handle all of them properly.
  * NodeNameDetailVH: This class initializes the Views. In general, you do not change here anything except the class names.
  * NodeNameEntity: This is the class responsible for the instance of your node. Here, you add required parameters that may be specified by the user to handle your node. The parameters each node is required to have are width, height and topic, where width and height specify the size your node is displayed in the Viz Tab of the app.
  * NodeNameView: This class specifies how the data, which is received and processed by the NodeNameData class, is visualized.

* Add to the app/src/main/res/layout folder a widget_detail_nodename.xml. Again, we recommend to simply copy an existing node file and rename it. In general, none or just a few changes have to be made.

* Finally, add to the array list widget_names from the app/src/main/res/values/widgets.xml a new item NodeName and to the array list widget_descr a short description for your widget. If your app requires further resources, feel free to add them here also.

* Compile everything and your node should appear in the selection list in the Details Tab of the app. If something does not work as expected, please first check if you did all the naming conventions correctly, they are case sensitive.

_More info on how to add widgets [here at ROS-Mobile wiki.](https://github.com/ROS-Mobile/ROS-Mobile-Android/wiki/How-to-contribute%3F#add-your-own-nodes--widgets)_


## Layout
This includes all XML files for widgets and other app views.

*../app/src/main/res/layout/*

More info on widgets [here at ROS-Mobile wiki.](https://github.com/ROS-Mobile/ROS-Mobile-Android/wiki/How-to-contribute%3F#add-your-own-nodes--widgets)

## offline GPS maps
*../app/src/main/assets/NCalBig.gemf*