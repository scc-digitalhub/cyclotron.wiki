The OpenLayers Map Widget wraps [OpenLayers version 4.6.5](https://openlayers.org/en/v4.6.5/apidoc/) to create dynamic maps and represent geographical data. The following table illustrates the configuration properties available (required properties are marked in **bold**).

Property           | JSON Key                   | Default       | Description
------------------ | -------------------------- | ------------- | --------------
**Center**         | **center.x**, **center.y** |               | X and Y coordinates to center the map on
**Zoom**           | **zoom**                   |               | Zoom level (0 is zoomed out)
Data Source        | dataSource                 |               | Name of the Data Source providing data for the overlays
Layers             | layers                     | One OSM layer | Array of layers that will be added to the map (more details [below](https://github.com/smartcommunitylab/cyclotron/wiki/OpenLayers-Map-Widget#layers)).
Overlay Groups     | overlayGroups              |               | Groups of overlays that will be displayed over the map, attached to a given position (more details [below](https://github.com/smartcommunitylab/cyclotron/wiki/OpenLayers-Map-Widget#overlay-groups))
Controls           | controls                   |               | Array of controls that will be added to the map (more details [below](https://github.com/smartcommunitylab/cyclotron/wiki/OpenLayers-Map-Widget#controls))
DataSource Mapping | dataSourceMapping          |               | Mapping between overlay properties and Data Source fields (more details [below](https://github.com/smartcommunitylab/cyclotron/wiki/OpenLayers-Map-Widget#data-source-mapping))
Specific Events    | specificEvents             |               | Array of parameters (defined in the Parameters section) and widget events that can trigger their change (more details [below](https://github.com/smartcommunitylab/cyclotron/wiki/OpenLayers-Map-Widget#specific-events))
Projection         | projection                 | `EPSG:3857`   | Projection

### Layers
Layers property defines the layers that will be added to the OpenLayers map. Every layer must have a source, except VectorTile layers. Note that although OpenLayers provides many optional properties to configure layers, the current implementation of the OpenLayers Map Widget does not support all of them. If no layer type nor source are specified, a single Tile layer with an OSM (Open Street Map) source will be added to the map.

Refer to the following table to know how to configure layers:

Type       | Source          | Configuration Required | Notes
---------- | --------------- | ---------------------- | -----
Image      | ImageArcGISRest | No  | 
&nbsp;     | ImageCanvas     | Yes | 
&nbsp;     | ImageMapGuide   | No  | 
&nbsp;     | ImageStatic     | Yes | 
&nbsp;     | ImageWMS        | Yes | 
&nbsp;     | Raster          | Yes | 
Tile       | BingMaps        | Yes | 
&nbsp;     | CartoDB         | Yes | 
&nbsp;     | OSM             | No  | 
&nbsp;     | Stamen          | Yes | 
&nbsp;     | TileArcGISRest  | No  | 
&nbsp;     | TileDebug       | Yes | 
&nbsp;     | TileJSON        | Yes | 
&nbsp;     | TileUTFGrid     | Yes | 
&nbsp;     | TileWMS         | Yes | 
&nbsp;     | WMTS            | Yes | 
&nbsp;     | XYZ             | No  | 
&nbsp;     | Zoomify         | Yes | 
Heatmap    | Cluster         | Yes | Requires *Weight* property
&nbsp;     | Vector          | No  | Requires *Weight* property
Vector     | Cluster         | Yes | Can use *[Style function](https://openlayers.org/en/v4.6.5/apidoc/ol.html#.StyleFunction)* property
&nbsp;     | Vector          | No  | Can use *[Style function](https://openlayers.org/en/v4.6.5/apidoc/ol.html#.StyleFunction)* property
VectorTile | VectorTile      | No  | 

The configuration of sources is described in the documentation of [OpenLayers API](https://openlayers.org/en/v4.6.5/apidoc/ol.source.html). Note that the *Configuration* property can contain JavaScript code (see examples).

### Overlay Groups

### Controls

### Data Source Mapping

### Specific Events
Events generated exclusively by the OpenLayers Widget (see [Parameter-based Interaction](https://github.com/smartcommunitylab/cyclotron/wiki/Parameter-based-Interaction) page). They produce a value that will be stored in the given Parameter. Note that Parameters must be defined beforehand in the Parameters section of the dashboard.
If the slider has two handles, you can use the *Section* property to specify which handle will generate the event.

Event             | Value
----------------- | ---------
`clickOnOverlay`  | Name of the overlay clicked
`clickOnWMSLayer` | Feature Info

TODO.............

## Examples





### Basic slider with four pips matching slider values

```

```
