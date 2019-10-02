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

The following table lists which sources are valid for each type of layer:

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
Overlays are elements that will be displayed over the map and attached to a given position. Each of them can have its own style, positioning and content. They are selectable and the Name of the selected overlays can be stored in a Parameter (see [Specific Events](https://github.com/smartcommunitylab/cyclotron/wiki/OpenLayers-Map-Widget#specific-events)).

Every overlay must be part of a *group*, even if there is only one group on the map, and each group of overlays can have one overlay selected at a time. Let's say you want to place some red circles on cities and change them to blue when you click on them: if you want to have only one blue city at a time, you can have all the overlays in one group; if you want to have any number of blue cities at a time, you must add every city in a different group.

Note that overlays within the same group have their own template and style. The concept of group is only related to selection.

Each overlay has the following property:

TODO............

### Controls
Controls are graphical elements on a fixed position over the map. They can provide user input or information.

Control       | Description
------------- | -----------
Attribution   | Informational button showing the attributions for the map layer sources
MousePosition | Shows the coordinates of the mouse cursor
OverviewMap   | Shows an overview of the main map
ScaleLine     | Shows a scale line with rough Y-axis distances
Zoom          | Buttons for zoom-in and zoom-out
ZoomSlider    | Slider for zooming in or out
ZoomToExtent  | Button for zooming to an extent (default is zooming to zoom 0)

More information on controls can be found in the [OpenLayers API documentation](http://openlayers.org/en/latest/apidoc/ol.control.html), e.g. CSS classes to modify control styles.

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
