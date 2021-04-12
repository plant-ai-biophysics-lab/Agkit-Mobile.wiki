# General Locations
Agkit-Mobile  
└──app  
│ └───src  
│ │  └───main  
│ │     ├───java  
│ │     └───res  
│ └───release  
└───doc    
* app: Primary source code folder for app
  * src/main: Source Code  
    * java: Java files  
    * res: UI XML files  
  * release: Compiled .apk for release  
* doc: Javadocs  

# Important Locations
## Widgets
Code for widgets is split between multiple directories.  

Widget Logic: *../app/src/main/java/com/schneewittchen/rosandroid/widgets/*  

Widget Detail Layouts: *../app/src/main/res/layout*  
* This is not what the widgets look like in the VIZ tab, rather, what their configs look like in the DETAILS tab. Their VIZ appearance is defined in the *widgetName*View in the Java code section of the widget.  

List of widgets to appear on the add list in details tab: *../app/src/main/res/values/widgets.xml*  
More info on widgets [here at ROS-Mobile wiki.](https://github.com/ROS-Mobile/ROS-Mobile-Android/wiki/How-to-contribute%3F#add-your-own-nodes--widgets)  


## UI Functionality  
*../app/src/main/java/com/schneewittchen/rosandroid/ui*  

This includes all XML files for widgets and other app views.  
* Widget detail files are named: widget_detail_*widgetName*  
* Other general layout items or fragments are named: fragment_*fragementName*  

## offline GPS maps
*../app/src/main/assets/NCalBig.gemf*