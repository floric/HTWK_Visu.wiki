To get the whole osm-data it is necessary to download pbf files from here: 
http://download.geofabrik.de/

Download osmctools with:
`sudo apt-get install osmctools`

To extract the osm file from the given pbf file use:
`osmconvert sachsen-latest.osm.pbf --all-to-nodes -o=sachsen.osm`

To filter:
`osmfilter sachsen.osm --keep="aeroway=* or bus=yes or tram=* or train=* or railway=* or highway=* or amenity=* or healthcare=* or tourism=museum or research_institution=yes" > sachsen-filtered.osm`

For bigger data-files use: `osmconvert germany-latest.osm.pbf --all-to-nodes --max-objects=5000000000 -o=germany.osm`
