Process:

- search (Google, Docker Hub, GitHub) for "geo" or "gis" of "foss4g" and "Docker"
- check documentation - if it exists (e.g. non-empty description on Hub, link to GitHub with README, ...)
- test image

| Project | Image on Hub | Maintainer | Link | Specific goals / target users? | License | Base image | Comments |
| --- | --- | --- | --- | --- | --- |
| degree | `...` | Degree TMC | https://github.com/tfr42/deegree-docker | - | NA | `tomcat:8-jre7` and `java:8` (which is `debian:jessie`) | aslo docker-compose with PostGIS, [extensive docs from FOSS4G '16](https://docs.google.com/document/d/1DEcTxNKMtJD3LjONKz4O9umowTh3KnMfDB4cuDYBGfI/edit#heading=h.c7bibbfs1pv) |
| PostGIS |  
| qgis
| postgres/postGIS
| geoserver
| mapserver
| geogig
| tileserver-mapnik
| osm2vectortiles
| mapsherpa
| mapcache
| geoblacklight
<!--| Project | Image on Hub | Maintainer | Link | Specific goals / target users? | License | Base image | Comments |-->
| orfeo
| imagemagick
| gdal | `geodata/gdal` | [GeoData Institute](https://github.com/geo-data) | https://github.com/geo-data/gdal-docker | build specific versions of gdal from source, see [tags](https://hub.docker.com/r/geodata/gdal/tags/) | - | `ubuntu:trusty` | some forks, e.g. [geometalab](https://hub.docker.com/r/geometalab/gdal-debian/), compare on GitHub before use |
| gdal | `spara/gdal_ef` | independent | https://github.com/spara/gdal-docker | demo FOSS4G-NA 2016 | - | `ubuntu:trusty` | - |
| pdal
| saga
| grass
| opticks
| cartodb
| nominatim
| osmtools
<!--| Project | Image on Hub | Maintainer | Link | Specific goals / target users? | License | Base image | Comments |-->
| orsm
| osmosis
| osm2pgsql
| r-spatial
| neo4j-spatial
| ckan-spatial
| ubuntugis-docker
| elasticsearch
| mongodb
| mapnik
| sahana
| geonode
| geosuite
| landsat-base
| cesium terrain server
| geonetwork
| shapely
| fiona
| landsat
| geomesa
| opendronemap
| geodocker-cluster

## Projects with (many) more images

- GDAL: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=gdal&starCount=0>

## Sources

- https://2016.foss4g-na.org/session/spatial-data-processing-docker (see slides)