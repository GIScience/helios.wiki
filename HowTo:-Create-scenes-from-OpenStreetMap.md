## 1. Getting OpenStreetMap (OSM) data

* Go to [www.openstreetmap.org](https://www.openstreetmap.org) 
* Search for the desired place (e.g. Heidelberg)
* Select _Export_ (green top button)
* Select _Manually select a different area_ and define the region of interest
* Select _Export_ (blue button below the region's coordinates)
* A file named _map.osm_ will be downloaded in your computer

[[images/osm.png]]

## 2. Converting OSM data into a 3D model

* Go to [osm2world.org](http://osm2world.org/) and download the latest build  
Alternatively, get the last version from the [github repository](https://github.com/tordanik/OSM2World)
* Run the executable (``` java -jar OSM2World.jar ```)   
 Then select _File_ > _Open OSM File_ and once loaded _File_ > _Export OBJ File_  
Alternatively, use the following command:  
```java -jar OSM2World.jar -i map.osm -o map.obj ```  
This will generate the 3D model files _map.obj_ and _map.obj.mtl_

### 2.1. (Optional) Adding terrain elevation
Note that OSM data lacks elevation data, so that the generated terrain will be flat. However, it is possible to use elevation data from the Shuttle Radar Topography Mission (SRTM) (see [wiki.openstreetmap.org/wiki/SRTM](https://wiki.openstreetmap.org/wiki/SRTM)). The process is as follows:
   
* Create a OSM2World configuration file name _config.properties_ with the following content:   
```srtmDir = SRTM```
* Create a folder named _SRTM_ in the OSM2World root folder   
* Run OSM2World using the configuration:  
```java -jar OSM2World.jar -i map.osm -o map.obj --config config.properties ```  
This will display a message indicating what STRM files are needed:  
``` warning: missing SRTM tile N49E008.hgt```
* Download the missing SRTM files into the _SRTM_ folder.   
Recommended source: [SRTMGL1 from USGS EROS Center](https://e4ftl01.cr.usgs.gov/MEASURES/SRTMGL1.003/) (requires account) 
* Rerun OSM2World:  
```java -jar OSM2World.jar -i map.osm -o map.obj --config config.properties ```  

