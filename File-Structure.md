# Important Locations
## Widgets
Code for widgets is split between multiple directories.

Java code widget: *../app/src/main/java/com/schneewittchen/rosandroid/widgets/*

widget layouts: *../app/src/main/res/layout*
* This is not what the widgets look like in the VIZ tab, rather, what their configs look like in the DETAILS tab. Their VIZ appearance is defined in the *widgetName*View in the Java code section of the widget.

list of widgets to appear on the add list in the app: *../app/src/main/res/values/widgets.xml*

## Layout
This includes all XML files for widgets and other app views. 

*../app/src/main/res/layout/*

More info on widgets [here at ROS-Mobile wiki.](https://github.com/ROS-Mobile/ROS-Mobile-Android/wiki/How-to-contribute%3F#add-your-own-nodes--widgets)

## offline GPS maps
*../app/src/main/assets/NCalBig.gemf*