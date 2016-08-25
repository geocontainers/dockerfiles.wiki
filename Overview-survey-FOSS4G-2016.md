**Process:**

- search (Google, Docker Hub, GitHub) for "geo" or "gis" of "foss4g" and "Docker"
- Is Dockerfile available? if yes, then ...
- check documentation - if it exists (e.g. non-empty description on Hub, link to GitHub with README, license as LICENSE txt file or better within Hub's description ...) and suffices to execute and check the image, then ...
- test image, if it runs and test in docs work, add it

| Project | Image on Hub | Maintainer | Link | Specific goals / target users? | License | Base image | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- |
| degree | `tfr42/deegree` | Degree TMC | https://github.com/tfr42/deegree-docker | - | NA | `tomcat:8-jre7` and `java:8` (which is `debian:jessie`) | aslo docker-compose with PostGIS, [extensive docs from FOSS4G '16](https://docs.google.com/document/d/1DEcTxNKMtJD3LjONKz4O9umowTh3KnMfDB4cuDYBGfI/edit#heading=h.c7bibbfs1pv) |
| PostGIS | `mdillon/postgis` | Mike Dillon/Appropriate Computing | https://github.com/md5/docker-postgis | - | file `LICENSE` | `postgres:9.5` | simple and good |
| PostGIS | `neowaylabs/postgis` | NeowayLabs, 3rd party | https://github.com/NeowayLabs/docker-postgis | goals | License | `neowaylabs/baseimage` | install from http://apt.postgresql |
| PostGIS | `camptocamp/postgis` | capmtocamp, 3rd party | https://github.com/camptocamp/docker-postgis | base image for own config | - | `postgres:9.5` | installs from sources, documentation recommends usage as a base image |
| PostGIS | `kartoza/postgis` | kartoza/Tim Sutton, 3rd party | https://github.com/kartoza/docker-postgis | Ready to run PostGIS geospatial databaseg | - | `debian:stable` | installs from http://apt.postgresql |
| QGIS Desktop | `kartoza/qgis-desktop` | kartoza/Tim Sutton, 3rd party | https://github.com/kartoza/docker-qgis-desktop | complete replacement for usage on Desktop, see <http://kartoza.com/qgis-desktop-in-docker/> | - | `kartoza/qgis-base` | good instructions, including docker-compose with a postgis server; [QGIS community is on Docker Hub](https://hub.docker.com/u/qgis/ but not with a QGIS image |
| QGIS Server | `kartoza/qgis-server` | kartoza/Tim Sutton | https://github.com/kartoza/docker-qgis-server | comlete replacement for usage on Desktop, see <http://kartoza.com/qgis-desktop-in-docker/> | - | `kartoza/qgis-desktop` | good instructions |
| QGIS Desktop | `timcera/qgis-desktop-ubuntu` | timcera, 3rd party | https://github.com/timcera/qgis-desktop-ubuntu | "Instead of compiling, this image is [..] latest QGIS" | - | `ubuntu:xenial` and UbuntuGIS repos | instructions for run script including mounting as setting user, untested but looks promising |
| QGIS Desktop | `elpaso/qgis-testing-environment` | elpase, 3rd party | - | Simple container for testing QGIS Desktop and for executing unit tests inside a real QGIS instance | - | ? | incl. instructions for running on Travis, uses xhost forwarding (dont forget to `xhost -` when youre done) |
| QGIS MapServer + web client | `opengisch/qgis-server-webclient` | opengis.ch, 3rd party | https://github.com/opengisch/docker-qgis-server-webclient | goals | - | `debian:stable` | [QGIS community is on Docker Hub](https://hub.docker.com/u/qgis/ but not with a QGIS image |
| QGIS Server | `kartoza/qgis-server` | kartoza, 3rd party | https://github.com/kartoza/docker-qgis-server | A simple docker container that runs QGIS Server | - | `kartoza/qgis-desktop` |  |
| postgres/postGIS | Hub | Maintainer | Link | goals | License | Base | Comments |
| GeoServer | `winsent/geoserver` | [winsento](https://github.com/winsento)/"ololoteam", independent | https://bitbucket.org/ololoteam/geoserver-docker | unclear - production? | - | | uses Oracle Java; well documented |
| MapServer | `geodata/mapserver` | [GeoData Institute](https://github.com/geo-data), 3rd party  | https://github.com/geo-data/mapserver-docker | mapserver with a "broad range of options enabled including a comprehensive GDAL library" | - | `geodata/gdal:latest` | good instructions |
| geogig | `kartoza/geogig` | kartoza/Tim Sutton, 3rd party | https://github.com/kartoza/docker-geogig | ? | - | `ubuntu:14.04` | clear instructions; untested |
| geogig server and cli | `jasoncallaway/geogig-server` and `jasoncallaway/geogig-cli` | Jason Callaway, 3rd party | https://github.com/jason-callaway | ? | - | `centos:latest` | under development, untested |
| tileserver-mapnik | `klokantech/tileserver-mapnik` | [klokantech](https://hub.docker.com/u/klokantech/) | https://github.com/klokantech/tileserver-mapnik | Mapnik based map tileserver generating raster tiles from MapBox Studio project & custom vector tiles | file `License` | `node:0.10` | installation instructions just refer to the Dockerfile - nice! see [instructions by osm2vectortiles](http://osm2vectortiles.org/docs/serve-raster-tiles-docker) |
| gdal | `geodata/gdal` | [GeoData Institute](https://github.com/geo-data), 3rd party | https://github.com/geo-data/gdal-docker | build specific versions of gdal from source, see [tags](https://hub.docker.com/r/geodata/gdal/tags/) | - | `ubuntu:trusty` | some forks, e.g. [geometalab](https://hub.docker.com/r/geometalab/gdal-debian/), compare on GitHub before use |
| gdal | `spara/gdal_ef` | 3rd party | https://github.com/spara/gdal-docker | demo FOSS4G-NA 2016 | - | `ubuntu:trusty` | - |
| Cartaro | `geops/cartaro` | [Cartaro]() | https://www.drupal.org/node/2579221 | - | - | `` | good docs, works |
| pdal | `pdal/pdal` | PDAL maintainers | www.pdal.io/workshop/docker.html | PDAL stands on the shoulders of giants. It uses GDAL, GEOS, and many other dependencies. Because of this, it is very challenging to build it yourself. We could easily burn an entire workshop learning the esoteric build miseries of PDAL and all of its dependencies. Fortunately, Docker will allow us to use a fully-featured known configuration to run our examples and exercises without having to suffer so much. | License | `pdal/dependencies`, [which is based on](https://github.com/PDAL/PDAL/blob/master/scripts/docker/dependencies/Dockerfile) `ubuntu:15.04` | great docs; build libs from source;  |
| saga | `ntonshevtsov/saga-gis` |  | - | - | - | `-` | no Dockerfile, but works! Use `xhost +` before and `xhost -` after |
| grass | `geodata/grass` | [GeoData Institute](https://github.com/geo-data), 3rd party | https://github.com/geo-data/grass-docker | specific subservsion version of grass compiled against specific gdal version | - | `ubuntu:trusty` | good instructions for usage and build, GRASS is build outside of container, see Makefile in repo |
| opticks | `toddstavish/opticks` | Todd Stavish | https://github.com/toddstavish/Dockerfiles | - | - | `ubuntu:15.04` | run with `docker run -i -t -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=unix$DISPLAY -v $(pwd)/tmp:/home/data toddstavish/opticks` |
| opticks | `tclarke/opticks` | Trevor R.H. Clarke/Opticks | https://github.com/tclarke/opticks-docker | - | - | `centos:centos7` | good documentation, error on run; |
| CartoDB | `sverhoeven/cartodb` | Stefan Verhoeven, 3rd party | https://github.com/sverhoeven/docker-cartodb | fully working cartodb development solution without the installation hassle. | `ubuntu:14.04` | large image; includes multiple "apps" (postgres, node, redis-server); use together with nginx proxy in container: <https://hub.docker.com/r/spawnthink/cartodb-nginx/> |
| nominatim | `helvalius/nominatim-docker-development` | helvalius, 3rd party | https://github.com/helvalius/nominatim-docker | builds current master > development | - | `ubuntu:14.04` | includes PG database and apache2 |
| nominatim | `mediagis/nominatim` | [winsento](https://github.com/winsento)/mediagis, 3rd party | https://github.com/mediagis/nominatim-docker | "100% working container" | - | `ubuntu:trusty` | fork by [cartography](https://github.com/cartography/nominatim-docker), test data is in Monaco |
| osmtools | `mediagis/osmtools` | [winsento](https://github.com/winsento)/mediagis, 3rd party | https://github.com/mediagis/osmtools | package CLI tools osmconvert, osmfilter, osmupdate | - | `ubuntu:latest` | fork by [cartography](https://hub.docker.com/r/cartography/osmtools/) |
| osrm (Frontend, Backend) | `cartography/osrm-backend-docker` and `docker pull cartography/osrm-frontend-docker` | Project-OSRM | http://project-osrm.org/ | - | LICENSE.txt | `ubuntu:trusty` | untested, documentation seems good |
| osmosis | `farberg/openstreetmap-osmosis-docker` | Dennis Pfisterer | https://github.com/pfisterer/openstreetmap-osmosis-docker | - | - | `debian:jessie` | not much, but works |
| osmosis | `ferimer/osmosis` | [Ferimer](https://ferimer.es/) | https://github.com/ferimer/docker-osmosis | - | - | `debian:latest` | not much, but works; "latest" tag missing, not well maintained |
| osmosis + Jenkins | `henkel/jenkins-slave-osmosis` | Philipp Henkel | https://github.com/henkel/jenkins-slave-osmosis | presumably for automation? | - | `debian:latest` | untested (quite specific use case) |
| osm2pgsql | `` | James Badger/openfirmware | https://github.com/openfirmware/docker-osm2pgsql | A Docker image with osm2pgsql, the tool for importing OpenStreetMap data into a Postgresql database. | - | `debian:wheezy` | [many images exist](https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=1&q=osm2pgsql&starCount=0), untested, could profit from docs including postgres |
| OSM-ready postgres | `openfirmware/postgres-osm` | James Badger/openfirmware | https://github.com/openfirmware/docker-postgres-osm |The base postgres image from Docker with extensions for importing OpenStreetMap data. | - | `postgres:9.3.6` | README says it is unfinished |
| r-spatial | `achubaty/r-spatial-base` and `achubaty/r-spatial-devel` | Alex Chubaty | https://github.com/achubaty/rocker-files | extend Rocker base image with spatial packages | License | `rocker/r-base:latest` respectively `rocker/r-devel:latest` |  |
| neo4j-spatial | `jeffreyjharris/docker-neo4j-spatial` | Kenny Bastani, 3rd party | https://github.com/jeffreyjharris/docker-neo4j-spatial | goals | - | `java:openjdk-8-jdk` | open at <http://localhost:7474/browser/>; extension/fork of `kbastani/docker-neo4j` |
| ubuntugis-docker | `javimarlop/ubuntugis-docker`  | Martinez-Lopez Javier, 3rd party | https://github.com/javimarlop/ubuntugis-docker | VM using Docker for Geospatial Analysis | - | `ubuntu:14.04` | untested; really installs a lot of stuff, not best use of Docker |
| mapnik | `mapsquare/mapnik3` | [mapsquare](https://hub.docker.com/u/mapsquare/) | https://github.com/jawg/docker-mapnik3 | - | - | `debian:jessie` | versions as tags; untested, partial instructions only |
| GeoNode | `openmarble/arch-geonode` | Maintainer | https://github.com/OpenMarble/geomelting | - | - | `openmarble/arch-imaging:latest` | lacking documentation, run with `docker run -it --rm -p 8000:8000 -p 8080:8080 openmarble/arch-geonode` and open GeoNode at http://localhost:8000/ (login with admin/admin) or GeoServer at http://localhost:8080/geoserver/web/ |
| geosuite | `devdattat/docker-opengeosuite` | Devdatta Tengshe | https://github.com/devdattaT/docker-OpenGeoSuite | - | MIT | `ubuntu:14.04` | incomplete instructions; Dockerfile has no start command... cannot work  |
| cesium terrain server and cesium.js | `geodata/cesium-terrain-server` | [GeoData Institute](https://github.com/geo-data), 3rd party  | https://github.com/geo-data/cesium-terrain-server | goals | - | Base | good documentation, untested because tiles must be created first |
| GeoNetwork | `geonetwork/geonetwork` | geonetwork | https://github.com/geonetwork/core-geonetwork/tree/develop/docker | - | - | `tomcat:8.0` | not well documented, though mainted by original devs; open at `<ip>:8080/geonetwork` |
| GeoNetwork | `oscarfonts/geonetwork` | Oscar Fonts (geomati.co) | https://github.com/oscarfonts/docker-geonetwork | goals | - | `tomcat:8-jre8` | reasonable documetation, newer fork of [elitojordan](https://hub.docker.com/r/eliotjordan/geonetwork-docker/), open at <http://localhost:8888/geonetwork> |
| landsat-util | `developmentseed/landsat-util` | [developmentseed](https://developmentseed.org/) | https://pythonhosted.org/landsat-util/installation.html?highlight=docker#docker | goals | - | `ubuntu:14.04` | has several related images, see <https://hub.docker.com/u/developmentseed/> |
| opendronemap | `opendronemap/opendronemap` | [OpenDroneMap](https://github.com/OpenDroneMap) | https://github.com/OpenDroneMap/OpenDroneMap | OpenDroneMap is a tool to postprocess drone, balloon, kite, and street view data to geographic data. | - | `ubuntu:14.04` | not tested, but good documentation available |
| GeoMOOSE | - | [GeoMOOSE](http://www.geomoose.org/) | https://github.com/geomoose/docker-geomoose | demo and [development environment](http://www.geomoose.org/releases/2.9.0.html#release) | MIT | `ubuntu:trusty` | must build yourself, but very good documentation |
| MapFish Print | `unknownlighter/mapfish-print` | Maintainer | https://bitbucket.org/lighter/mapfish-print | - | - | `tomcat:8-jre7` | No documentation, but just open http://localhost:8080/  |
| MapGuide | `jumpinjackie/mapguide-base` | Jackie Ng | https://github.com/jumpinjackie/mapguide-centos-docker | as a base image? | - | `centos:centos6` | Dockerfile is missing command, run with `docker run --rm -it -p 8008:8008 jumpinjackie/mapguide-base /usr/bin/supervisord`, but only shows [error](https://github.com/jumpinjackie/mapguide-centos-docker/issues/4 |
| pycsw | `geocontainer/pycsw` | [Geocontainers](http://geocontainers.org/) | https://github.com/geocontainers/dockerfiles | - | - | `alpine:3.4` | very short documenation only, simply open CSW Capabilities at http://<ip>/ |
| pycsw | `birdhouse/pycsw` | [Birdhouse](http://bird-house.github.io/) | https://github.com/bird-house/birdhouse-playground | - | - | `birdhouse/bird-base:latest` | no docs; only pycsw 1.10.3, but Capabilities available at http://<ip>:8082/csw?service=CSW&request=GetCapabilities |
| pycsw | `datagov/catalog-pycsw` | [U.S. General Services Administration](https://github.com/GSA) | datagov/catalog-pycsw | [production use for catalog.data.gov](https://github.com/GSA/catalog-app) | - | `ubuntu:14.04` | tailored to their installation, docs lacking; run with `` and should be available at http://<ip>/csw - does not work! |
| pycsw | `axiom/docker-pycsw` | [Axiom Data Science](http://axiomdatascience.com/) | https://github.com/axiom-data-science/docker-pycsw | testing as well as production | - | `phusion/baseimage:0.9.18` (Ubuntu++) | good documentation, [currently not working though](https://github.com/axiom-data-science/docker-pycsw/issues/1) |
| Zoo-Project | `yoms/zoo-project` | yomd | https://github.com/yoms/zoo-project | - | file `LICENSE` | `centos:6.7` | no documentation, seems to start but don't know where to look next |
| Team Engine | `tfr42/teamengine` | tfr42 | https://hub.docker.com/r/tfr42/teamengine/ | - | - | `-` | Dockerfile missing, but good instructions |
| 52°North WPS | `ciwater/n52wps` | Tethys Platform, 3rd party | https://github.com/CI-WATER/tethys_docker
 | 52 North Web Processing Service with GRASS and Sextante backends enabled. | - | ` ubuntu:14.04` | good instructions, several processing backends included  |
| 52°North WPS | `zuncle/52n-wps` | Xavier Thomas, 3rd party | https://bitbucket.org/zuncle/docker | - | - | `zuncle/tomcat8-oracle-java8` | installs from source using Maven |
| 52°North WPS | `geocontainers/52n-wps` | [Geocontainers](http://geocontainers.org/) | https://github.com/geocontainers/dockerfiles/tree/master/52n-wps | ? | - | `tomcat:9` | - |
| 52°North SOS | Hub | Maintainer | Link | goals | License | Base | only makes sense when using compose file, which includes PostGIS, work in progess at <https://github.com/geocontainers/dockerfiles/issues/4> |
| epsg.io | `klokantech/epsg.io` | [klokantech](https://hub.docker.com/u/klokantech/) | https://github.com/klokantech/epsg.io | - | file `LICENSE` | `klokantech/gdal:1.11` | Run with `-p 8080:8080` to open at <http://localhost:8080/> Run a clone in you local network |
| osm2vectortiles | multiple | [osm2vectortiles](http://osm2vectortiles.org/) | https://hub.docker.com/r/osm2vectortiles/ | - | - | multiple | see also tileserver-mapnik by klokantech |
| mapcache | `pamtrak06/mapcache-ubuntu14.04` | - | https://github.com/pamtrak06/mapcache-ubuntu14.04 | - | - | `pamtrak06/ubuntu14.04-apache2-python` | ... untested |
| mapcache | `camptocamp/mapcache` | [camptocamp](https://github.com/camptocamp) | https://github.com/camptocamp/docker-mapcache | - | - | `` | ... untested |
| geoblacklight | `geoblacklight/geoblacklight` | [GeoBlacklight](http://geoblacklight.org) | https://github.com/geoblacklight/geoblacklight-docker | - | - | `rails:4.2.3` | detailed instructions, including image with test data; see also [docker-compose configuration](https://hub.docker.com/r/geoblacklight/geoserver/) and open at http://localhost/catalog |
| Jupyter Notebook | `dcal12/python-geospatial` | Doug Callaway/DCAL12 |  https://github.com/DCAL12/docker-python-geospatial | - | `jupyter/base-notebook:latest` | works, very small dockerfile but lacks docs/examples |

## Projects with (many) more images, only the most downloaded/starred were checked

- GDAL: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=gdal&starCount=0>
- nominatim: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=1&q=nominatim&starCount=0>
- QGIS: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=qgis&starCount=1>
- PostGIS: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=postgis&starCount=0>
- tileserver-mapnik/mapnik: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=mapnik&starCount=0>
- osm2pgwsl: <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=osm2pgsql&starCount=0>
- CartodB, see <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=cartodb&starCount=0>

## Seen but sorted out

- https://hub.docker.com/r/kaiserpelagic/gdal-tile/ (no docs)
- https://hub.docker.com/r/jamesshoebox/nominatim-web/ (no Dockerfile)
- https://hub.docker.com/r/nicopace/nominatim-docker/ (did not start properly)
- https://hub.docker.com/r/tdgp/gdal/ (no Dockerfile)
- https://hub.docker.com/r/ordnancesurvey/nominatim-runner/ (no instructions, GitHub repo is gone)
- https://github.com/geo-data/openstreetmap-website-docker (old!)
- https://hub.docker.com/r/radiantbluetechnologies/rialto-cesium/ (could be interesting fork, but no usage instructions)
- https://hub.docker.com/r/pamtrak06/grass7-ubuntu14.04/ (unclear why apache is needed, instructions end with docker exec - not well designed)
- https://github.com/dit4c/dockerfile-dit4c-container-qgis (by [DIT4C](http://dit4c.github.io/), 3rd party, based on `dit4c/dit4c-container-x11:debian`, no README/usage instructions)
- https://hub.docker.com/r/kaiserpelagic/mapnik2.3/ (no Dockerfile, no instructions)
- https://hub.docker.com/r/tnris/docker-node-mapnik/ (no Dockerfile, no instructions)
- https://hub.docker.com/r/instagis/mapnik/ (no Dockerfile, partial instructions)
- https://hub.docker.com/r/massimo1962/ckan-spatial/ (no Dockerfile, coarse instructions)
- https://hub.docker.com/r/agrian/ubuntugis/~/dockerfile/ (coarse instructions, actually not using ubuntugis)
- https://hub.docker.com/r/turnkeylinux/sahana-eden-14.1/ (and other repos under the same username) - see https://www.turnkeylinux.org/blog/14.0-optimized-builds-pt2-proxmox-opennode-docker#docker (no Dockerfile)
- https://hub.docker.com/r/segoerke (Sebastian Goerke) has geonetwork, geoserver, but no Dockerfiles
- https://hub.docker.com/r/jusabatier/georchestra_geonetwork/ (warfiles are mounted at build time - not transferable, not documented)
- https://hub.docker.com/r/ioos/catalog-docker-pycsw/ by [IOOS](https://ioos.us/) (no docs; tailored to IOOS deployment, also CKAN as base image...)
- https://github.com/GeographicaGS/Docker-PyCSW (not on Docker Hub)
- https://hub.docker.com/u/mapsherpa/ (no Dockerfiles, not documentation)
- https://hub.docker.com/r/kevensen/docker-geosuite/ (no working builds)


## TODO (help welcome!)

- SciDB: https://github.com/albhasan/docker_scidb
- https://hub.docker.com/u/gisjedi/
- landsat stuff, see <https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=landsat&starCount=0>
- Python geo: https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=python+geo&starCount=0
- https://www.locationtech.org/list-of-projects
- geomesa - https://locationtech.org/mhonarc/lists/geomesa-users/msg00686.html and https://hub.docker.com/r/jamesmcclain/geomesa/ could be starting points
- **whole of quai.io**
- GRASS with UI, see https://github.com/wenzeslaus/grass-gis-docker

## Images and organisations with geo/GIS relation

- R: [Rocker](https://hub.docker.com/r/rocker)
- Geospatial Jupyter: <https://hub.docker.com/r/weihanglo/geo-jupyter/>
- [GeoDocker Cluster](https://github.com/geodocker/geodocker) is a collection of Docker images encapsulating a distributed geo-processing platform based on GeoTrellis, GeoMesa, and GeoWave. Images are [on quay.io](https://quay.io/organization/geodocker).

## docker-compose configurations

- https://github.com/gisjedi/docker-compose-modis
- https://github.com/gisjedi/docker-compose-geodata

## Sources

- https://2016.foss4g-na.org/session/spatial-data-processing-docker (see slides)