# Implement 3D scene visualization support using Cesium and integrate with MapMint

<p align="left">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/mapmint.webp" width="80" height="80" >
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/plus.png" width="80" height="80">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/cloudanchor.png" width="90" height="90">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/ardraw.png" width="90" height="90">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/ruler.png" width="75" height="75">
</p>

## Google Summer of Code 2019

* Author   - [Aniket Giri](https://wiki.osgeo.org/wiki/User:AniketGiri)
* Mentor 1 - [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay)
* Mentor 2 - [Rajat Shinde](https://wiki.osgeo.org/wiki/User:Djay)
* Mentor 3 - [Venkatesh Raghavan](https://wiki.osgeo.org/wiki/User:Venka)
* Mentor 4 - [Sittichai choosumrong](https://wiki.osgeo.org/wiki/Sittichai_choosumrong)
* Mentor 5 - [Samuel Souk aloun]()
* Organization - [OSGeo](http://www.osgeo.org/), [MapMint](http://mapmint.com/)
* Developer Community - [The ZOO Project](http://www.zoo-project.org/)

### Abstract 
MapMint is a geographic information system (GIS) software on the Internet that facilitates the deployment of spatial data infrastructures (SDI). MapMint is for individuals and organizations wishing to manage and optimize SDI establishment and deployment of dynamic mapping applications. The application centralizes and simplifies a number of GIS and WebGIS functionality. SDI comprises the geographic data, metadata, tools (MapMint web software), and data (in the form of images, location) recorded by the users. All these components are connected interactively to use spatial data efficiently and flexibly. MapMint integrates multiple software in a complete and consistent web mapping platform, thus supporting users to build their maps and web applications. These web services are built on top of the ZOO-Project. Different functionality provided by the application based on user rights are :
* **Importing and storing vector and raster GIS data:**  Vector data are a representation of real-world data using points, lines, and polygons. This representation makes it easier to query and create a topographic relationship between objects in the image. Raster data consist of a matrix of cells (or pixels) where each cell value represents information.
* **Support for querying and publishing geographic data using  WFS, WMS, and WMTS standards:** 
The [Open Geospatial Consortium](http://www.opengeospatial.org/ogc) (OGC) [Web Feature Service](http://www.opengeospatial.org/standards/wfs) (WFS) interface standard provides an interface allowing a request for geospatial features across the web using platform-independent calls. [Web Map Service](http://www.opengeospatial.org/standards/wms) (WMS) is also a standard protocol developed by OGC for serving georeferenced maps over the internet. [Web Map Tile Service](http://www.opengeospatial.org/standards/wmts) (WMTS) shows pre-rendered or run-time computed georeferenced map tiles over the internet example google maps
* **Support for composing and storing maps:**
The application allows the user to compose and store maps as the project (map files), configure and generate mapping applications, and run the cartographic portal along with viewing and sharing maps


MapMint is a complete web mapping platform and has support for several features. ZOO-Project is an open WPS platform that supports MapMint to run applications by acting as SDI for MapMint. MapMint also makes use of MapServer to add capabilities to an application like Web Map Service (WMS) for visualization of map tiles, Web Feature Service (WFS) to generate vector data and make it platform-independent, and Web Coverage Service (WCS) for accessing image data.


### Motivation: 
The project focuses on **Implement 3D scene visualization support using Potree and integrate with MapMint**. The motivation for the project was to allow viewing data in three dimensions that give users a new persprective. since 3D viewing can provide insights that would not be readily possible from the same data's georeferenced map. For example, instead of inferring a valley's presence from the configuration of contour lines, users can see the valley and perceive the difference in height between the valley floor and a ridge.



### MapMint before GSoC 2019:

MapMint was MapMint4ME is an android application with the capability to record data on the field to take photos, record their position, and view their current location on a map based on the configuration settings of their MapMint server. When the user returns to a place with access to the internet, the recorded data can be uploaded back to the MapMint server. MapMint4ME is also able to store media files and able to receive data directly from sensors. 


<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/mapmint-arch.png" width="600" height="400" >
</p>


### Updates in MapMint4ME during GSoC 2019:

Augmented Reality support is added to the MapMint4ME along with the above-mentioned features. Under Augmented Reality stream mainly three different features were added to the MapMint4ME using [Google ARCore](https://developers.google.com/ar/discover/). The added features are as follows:

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/comb.jpg" width="900" height="600" >
</p>

* **Cloud Anchor:** [Cloud Anchors](https://codelabs.developers.google.com/codelabs/arcore-cloud-anchors/#0) gives you the ability to create AR apps that share a common frame-of-reference, enabling multiple users to place virtual content in the same real-world location. A fundamental concept in ARCore is that of an Anchor, which describes a fixed position in the real world. The value of an Anchor's pose is automatically adjusted by ARCore as its motion tracking improves over time. Cloud Anchors are Anchors that are hosted in the cloud and can be resolved by multiple users to establish a common frame of reference across users and their devices. To share Cloud Anchor Id's among different user [Google Firebase](https://firebase.google.com/docs/android/setup) is used.

* **AR Draw:** [AR Drawing](https://experiments.withgoogle.com/arcore-drawing) allows the user to draw white lines in 3d space. It was initially made as a quick experiment of how to combine ARCore with openFrameworks but was expanded with native implementation in Java. It mainly has the functionality of detecting the 3d plane the user is drawing. For lines, there are three settings line width, smoothness and distance scale.

* **AR Scale:** Add functionality of measuring distance in realtime using an Augmented Reality ruler. The feature added can measure distance in horizontal along the plane detected or perpendicular to the surface detected. The distance measure is displayed in realtime. It also has the functionality to measure multiple distances in random directions by adding various drop points in the path of measurement.

### Future Opportunities: 

There are endless possibilities what we can do with [Augmented Reality](https://experiments.withgoogle.com/collection/ar). Adding more Augmented Reality support based on requirements can improve field data collection surely. Some of the updates that could be on AR Drawing as presently it cannot be shared between devices. Presently all three added features work separately we could find a way to combine all three together for better field data acquisition.

### Working and Example: 
A tutorial on how to use added functionalities and detailed stepwise working of the background of the MapMint4ME can be seen in the following link. [Example](https://github.com/AdityaChondke/MapMint4ME/wiki/Example-of-AR-support-on-MapMint4ME)

### Link to Repository: [Mapmint4ME](https://github.com/AdityaChondke/MapMint4ME)

### Link to Project's OSGeo Wiki-page: [Wiki-Page Link](https://wiki.osgeo.org/wiki/GSoC_2019_Adding_Augmented_Reality_(AR)_support_to_the_MapMint4ME_Android_Application)

### Repositories worked on:
#### [Final Repository](https://github.com/AdityaChondke/MapMint4ME)
### Other repositories
* https://github.com/AdityaChondke/MapMint4ME_Test
* https://github.com/AdityaChondke/MapMint4ME2
* https://github.com/AdityaChondke/MapMint4ME3
* https://github.com/AdityaChondke/cloud_anchor_java
* https://github.com/AdityaChondke/ar-drawing-java

### Other Important Links:

#### [GitHub Wiki page](https://github.com/AdityaChondke/MapMint4ME/wik)
#### [Google Drive Folder with Videos & APK](https://drive.google.com/open?id=1Y0-mqf3mnpkvpKMNgYJbLYszM6_mas4Z)
