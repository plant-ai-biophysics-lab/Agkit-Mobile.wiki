##### Installing and generating offline GPS Maps:
- Pre-Made map: [Google Drive](https://drive.google.com/file/d/1f4EueSAxT_MA9kzgfSMTMXJwo0Um6Vta/view?usp=sharing). Download and move to /ROS-Mobile/app/src/main/assets/ and follow "Build from source" instruction above
- Alternatively, download and install the latest stable version of [MOBAC](https://mobac.sourceforge.io/)
- Go to Atlas > New Atlas. Name the new atlas "NCalBig", and select the format "Osmdroid GEMF"
- Select Map source as "USGS National Map Satellite & Topo" and select zoom levels 1-15
- Select desired area for offline map, then click "Add selection" on the left bar
- Click "Create Atlas" to download and generate the map
- Move generated NCalBig.gemf file to /ROS-Mobile/app/src/main/assets/
- Follow build from source instructions [here](https://github.com/NoahTarr/Agkit-Mobile#built-from-source)