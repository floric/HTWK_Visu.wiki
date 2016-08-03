To get the whole osm-data it is necessary to download pbf files from here: 
http://download.geofabrik.de/

Download osmctools with:
`sudo apt-get install osmctools`

To extract the osm file from the given pbf file use:
`osmconvert sachsen-latest.osm.pbf --all-to-nodes -o=sachsen.osm`

To filter:
`osmfilter sachsen.osm  --keep="aeroway=terminal or aeroway=aerodrome or aeroway=helipad or bus=yes or tram=yes or train=yes or railway=station or amenity=hospital or amenity=pharmacy or amenity=dentist or amenity=veterinary or amenity=doctors or amenity=school or amenity=college or amenity=library or amenity=theatre or healthcare=blood_donation or tourism=museum or research_institution=yes" > sachsen-filtered.osm`

For bigger data-files use: `osmconvert germany-latest.osm.pbf --all-to-nodes --max-objects=5000000000 -o=germany.osm`
