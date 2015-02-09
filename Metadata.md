# Metadata

We provide extraction of metadata for the following services and their latest supported versions. For other versions the parser may not work correctly. Through downward compatibility the most older versions should work too!

## WMS
* used parser: xml2js
* extracted metadata: bbox as geojson polygon feature
* supported versions: 1.1.0

## WCS 
* used parser: xml2js
* extracted metadata: bbox as geojson polygon feature
* supported versions: 2.0

## WFS
* used parser: xml2js
* extracted metadata: bbox as geojson polygon feature
* supported versions: 1.1.0 - 2.0

## CSW
* used parser: xml2js
* extracted metadata: to come ...
* supported versions: 2.0.2

## SOS
* used parser: xml2js
* extracted metadata: bbox as geojson polygon feature
* supported versions: 1.0.0

## KML
* used parser: xml2js
* extracted metadata: bbox as geojson polygon feature
* supported versions: 2.2

## GML
* used parser: jsonix
* extracted metadata: bbox as geojson polygon feature
* supported versions: 2.1.2

## h-geo microformats
* used parser: microformat-node
* extracted metadata: bbox as geojson polygon feature
* supported versions: 2.0


**Don't forget to add the "Service = *your-ogc-service*" tag in the url you want to submit! Otherwise the url may not be routed to the right parser!**