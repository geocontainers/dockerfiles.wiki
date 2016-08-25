**Process:**

- search (Google, Docker Hub, GitHub) for "geo" or "gis" of "foss4g" and "Docker"
- Is Dockerfile available? if yes, then ...
- check documentation - if it exists (e.g. non-empty description on Hub, link to GitHub with README, ...) and suffices to execute and check the image, then ...
- test image, if it runs and test in docs work, add it

| Project | Image on Hub | Maintainer | Link | Specific goals / target users? | License | Base image | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- |
| degree | `...` | Degree TMC | https://github.com/tfr42/deegree-docker | - | NA | `tomcat:8-jre7` and `java:8` (which is `debian:jessie`) | aslo docker-compose with PostGIS, [extensive docs from FOSS4G '16](https://docs.google.com/document/d/1DEcTxNKMtJD3LjONKz4O9umowTh3KnMfDB4cuDYBGfI/edit#heading=h.c7bibbfs1pv) |
| PostGIS | Hub | Maintainer | Link | goals | License | Base | Comments |
| QGIS | Hub | Maintainer | Link | goals | License | Base | Comments |
| postgres/postGIS | Hub | Maintainer | Link | goals | License | Base | Comments |
| GeoServer | `winsent/geoserver` | [winsento](https://github.com/winsento)/"ololoteam", independent | https://bitbucket.org/ololoteam/geoserver-docker | unclear - production? | - | | uses Oracle Java |
| MapServer | `geodata/mapserver` | [GeoData Institute](https://github.com/geo-data), 3rd party  | https://github.com/geo-data/mapserver-docker | mapserver with a "broad range of options enabled including a comprehensive GDAL library" | - | `geodata/gdal:latest` | good instructions |
| geogig | Hub | Maintainer | Link | goals | License | Base | Comments |
| tileserver-mapnik | Hub | Maintainer | Link | goals | License | Base | Comments |
| osm2vectortiles | Hub | Maintainer | Link | goals | License | Base | Comments |
| mapsherpa | Hub | Maintainer | Link | goals | License | Base | Comments |
| mapcache | Hub | Maintainer | Link | goals | License | Base | Comments |
| geoblacklight | Hub | Maintainer | Link | goals | License | Base | Comments |
| Orfeo ToolBox (OTB) | Hub | Maintainer | Link | goals | License | Base | Comments |
| imagemagick | Hub | Maintainer | Link | goals | License | Base | Comments |
| gdal | `geodata/gdal` | [GeoData Institute](https://github.com/geo-data), 3rd party | https://github.com/geo-data/gdal-docker | build specific versions of gdal from source, see [tags](https://hub.docker.com/r/geodata/gdal/tags/) | - | `ubuntu:trusty` | some forks, e.g. [geometalab](https://hub.docker.com/r/geometalab/gdal-debian/), compare on GitHub before use |
| gdal | `spara/gdal_ef` | independent | https://github.com/spara/gdal-docker | demo FOSS4G-NA 2016 | - | `ubuntu:trusty` | - |
| pdal | Hub | Maintainer | Link | goals | License | Base | Comments |
| saga | Hub | Maintainer | Link | goals | License | Base | Comments |
| grass | `geodata/grass` | [GeoData Institute](https://github.com/geo-data), 3rd party | https://github.com/geo-data/grass-docker | specific subservsion version of grass compiled against specific gdal version | - | `ubuntu:trusty` | good instructions for usage and build, GRASS is build outside of container, see Makefile in repo |
| opticks | Hub | Maintainer | Link | goals | License | Base | Comments |
| cartodb | Hub | Maintainer | Link | goals | License | Base | Comments |
| nominatim | `helvalius/nominatim-docker-development` | helvalius, 3rd party | https://github.com/helvalius/nominatim-docker | builds current master > development | - | `ubuntu:14.04` | includes PG database and apache2 |
| nominatim | `mediagis/nominatim` | [winsento](https://github.com/winsento)/mediagis, 3rd party | https://github.com/mediagis/nominatim-docker | "100% working container" | - | `ubuntu:trusty` | fork by [cartography](https://github.com/cartography/nominatim-docker), test data is Monaco |
| osmtools | `mediagis/osmtools` | [winsento](https://github.com/winsento)/mediagis, 3rd party | https://github.com/mediagis/osmtools | package CLI tools osmconvert, osmfilter, osmupdate | - | `ubuntu:latest` | fork by [cartography](https://hub.docker.com/r/cartography/osmtools/) |
| orsm | Hub | Maintainer | Link | goals | License | Base | Comments |
| osrm (Frontend, Backend) | `cartography/osrm-backend-docker` and `docker pull cartography/osrm-frontend-docker` | Project-OSRM | http://project-osrm.org/ | - | LICENSE.txt | `ubuntu:trusty` | untested, documentation seems good |
| osmosis | Hub | Maintainer | Link | goals | License | Base | Comments |
| osm2pgsql | Hub | Maintainer | Link | goals | License | Base | Comments |
| r-spatial | Hub | Maintainer | Link | goals | License | Base | Comments |
| neo4j-spatial | Hub | Maintainer | Link | goals | License | Base | Comments |
| ckan-spatial | Hub | Maintainer | Link | goals | License | Base | Comments |
| ubuntugis-docker | Hub | Maintainer | Link | goals | License | Base | Comments |
| elasticsearch | Hub | Maintainer | Link | goals | License | Base | Comments |
| mongodb | Hub | Maintainer | Link | goals | License | Base | Comments |
| mapnik | Hub | Maintainer | Link | goals | License | Base | Comments |
| sahana | Hub | Maintainer | Link | goals | License | Base | Comments |
| GeoNode | Hub | Maintainer | Link | goals | License | Base | Comments |
| geosuite | Hub | Maintainer | Link | goals | License | Base | Comments |
| landsat-base | Hub | Maintainer | Link | goals | License | Base | Comments |
| cesium terrain server and cesium.js | `geodata/cesium-terrain-server` | [GeoData Institute](https://github.com/geo-data), 3rd party  | https://github.com/geo-data/cesium-terrain-server | goals | - | Base | good documentation, untested because tiles must be created first |
| GeoNetwork | Hub | Maintainer | Link | goals | License | Base | Comments |
| shapely | Hub | Maintainer | Link | goals | License | Base | Comments |
| fiona | Hub | Maintainer | Link | goals | License | Base | Comments |
| landsat | Hub | Maintainer | Link | goals | License | Base | Comments |
| geomesa | Hub | Maintainer | Link | goals | License | Base | Comments |
| opendronemap | Hub | Maintainer | Link | goals | License | Base | Comments |
| geodocker-cluster | Hub | Maintainer | Link | goals | License | Base | Comments |
| geomajas | Hub | Maintainer | Link | goals | License | Base | Comments |

| GeoMOOSE | Hub | Maintainer | Link | goals | License | Base | Comments |
| Mapbender | Hub | Maintainer | Link | goals | License | Base | Comments |
| MapBuilder | Hub | Maintainer | Link | goals | License | Base | Comments |
| MapFish | Hub | Maintainer | Link | goals | License | Base | Comments |
| gvSIG | Hub | Maintainer | Link | goals | License | Base | Comments |
| Marble | Hub | Maintainer | Link | goals | License | Base | Comments |
| FDO | Hub | Maintainer | Link | goals | License | Base | Comments |
| GEOS | Hub | Maintainer | Link | goals | License | Base | Comments |
| GeoTools | Hub | Maintainer | Link | goals | License | Base | Comments |
| OSSIM | Hub | Maintainer | Link | goals | License | Base | Comments |
| pycsw | Hub | Maintainer | Link | goals | License | Base | Comments |
| istSOS | Hub | Maintainer | Link | goals | License | Base | Comments |
| PyWPS | Hub | Maintainer | Link | goals | License | Base | Comments |
| Zoo-Project | Hub | Maintainer | Link | goals | License | Base | Comments |
| Team Engine | Hub | Maintainer | Link | goals | License | Base | Comments |
| MetaCRS | Hub | Maintainer | Link | goals | License | Base | Comments |

## Projects with (many) more images, only the most downloaded checked

- GDAL: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=gdal&starCount=0>
- nominatim: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=1&q=nominatim&starCount=0>

## Seen but sorted out

- https://hub.docker.com/r/kaiserpelagic/gdal-tile/ (no docs)
- https://hub.docker.com/r/jamesshoebox/nominatim-web/ (no Dockerfile)
- https://hub.docker.com/r/nicopace/nominatim-docker/ (did not start properly)
- https://hub.docker.com/r/tdgp/gdal/ (no Dockerfile)
- https://hub.docker.com/r/ordnancesurvey/nominatim-runner/ (no instructions, GitHub repo is gone)
- https://github.com/geo-data/openstreetmap-website-docker (old!)
- https://hub.docker.com/r/radiantbluetechnologies/rialto-cesium/ (could be interesting fork, but no usage instructions)

## TODO (help welcome!)

- https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=python+geo&starCount=0
- https://www.locationtech.org/list-of-projects

## High level projects with some geo/GIS relation

- R: [Rocker](https://hub.docker.com/r/rocker)

## Sources

- https://2016.foss4g-na.org/session/spatial-data-processing-docker (see slides)