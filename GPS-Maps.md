##### Installing and generating offline GPS Maps:
- Pre-Made map: [Google Drive](https://drive.google.com/file/d/1f4EueSAxT_MA9kzgfSMTMXJwo0Um6Vta/view?usp=sharing). Download and move to /ROS-Mobile/app/src/main/assets/ and follow "Build from source" instruction above. Courtesy of the USGS National Topo Map.
- Alternatively, download and install the latest stable version of [MOBAC](https://mobac.sourceforge.io/)
- Go to Atlas > New Atlas. Name the new atlas "NCalBig", and select the format "Osmdroid GEMF"
- Select Map source as "USGS National Map Satellite & Topo" and select zoom levels 1-15
- Select desired area for offline map, then click "Add selection" on the left bar
- Click "Create Atlas" to download and generate the map
- Move generated NCalBig.gemf file to /ROS-Mobile/app/src/main/assets/
- Follow build from source instructions [here](https://github.com/NoahTarr/Agkit-Mobile#built-from-source)

##### Switching from offline to online GPS Maps: 
- Open GpsView.java for editing
- Set map.SetUseDataConnection() from false to true
- Set tile source from offline to online source with map.SetTileSource()
- Comment out other code that initializes assets/NCalBig.gemf and new tile sources
- Turn on "Mobile data always active" in Android developer options. Requires SIM card. [Issue thread](https://github.com/ROS-Mobile/ROS-Mobile-Android/issues/9)
- Compile and test

