The OpenLayers Map Widget wraps [OpenLayers version 4.6.5](https://openlayers.org/en/v4.6.5/apidoc/) to create dynamic maps and represent geographical data. The following table illustrates the configuration properties available (required properties are marked in **bold**).

Property           | JSON Key                   | Default       | Description
------------------ | -------------------------- | ------------- | --------------
**Center**         | **center.x**, **center.y** |               | X and Y coordinates to center the map on
**Zoom**           | **zoom**                   |               | Zoom level (0 is zoomed out)
Data Source        | dataSource                 |               | Name of the Data Source providing data for the overlays
Layers             | layers                     | One OSM layer | Array of layers that will be added to the map (more details [below]()).
Overlay Groups     | overlayGroups              |               | Groups of overlays that will be displayed over the map, attached to a given position (more details [below]())
Controls           | controls                   |               | Array of controls that will be added to the map (more details [below]())
DataSource Mapping | dataSourceMapping          |               | Mapping between overlay properties and Data Source fields (more details [below]())
Specific Events    | specificEvents             |               | Array of parameters (defined in the Parameters section) and widget events that can trigger their change (more details [below]())
Projection         | projection                 | `EPSG:3857`   | Projection

### Layers
Layers property defines the layers that will be added to the OpenLayers map. Every layer must have a source, except VectorTile layers. Note that although OpenLayers provides many optional properties to configure layers, the current implementation of the OpenLayers Map Widget does not support all of them. If no layer type nor source are specified, a single Tile layer with an OSM (Open Street Map) source will be added to the map.

Refer to the following table to know how to configure layers:

Type | Source | Configuration Required | Notes
---- | ------ | ---------------------- | -----
Image | ImageArcGISRest | No  | 
      | ImageCanvas     | Yes | 
      | ImageMapGuide   | No  | 
      | ImageStatic     | Yes | 
      | ImageWMS        | Yes | 
      | Raster          | Yes | 

The configuration of sources is described in the documentation of [OpenLayers API](https://openlayers.org/en/v4.6.5/apidoc/ol.source.html). Note that the *Configuration* property can contain JavaScript code (see the examples section).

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



### Player
Player property specifies an optional play/pause button that will cause the slider to slide automatically after each interval of the specified length. The button is displayed before (if horizontal) or on top of (if vertical) the slider.

Property            | JSON Key         | Default | Description
------------------- | ---------------- | ------- | --------------
Show Player         | showPlayer       | `false` | Show player
Interval            | interval         | `1`     | Seconds between each sliding
Start On Page Ready | startOnPageReady | `false` | Start the player automatically when the page is loaded

### Pips
Pips are the points or scale displayed along the slider. Mode property configures the way pips are displayed:

* `Range` mode places a pip for every point specified in the range
* `Steps` mode places a pip for every step
* `Positions` mode places pips at percentage-based positions (percentages can be specified in Values option)
* `Count` mode generates a fixed number of pips (specified in Values option)
* `Values` mode is the same as Positions mode but with values instead of percentages

More details and examples are provided in the [noUiSlider documentation](https://refreshless.com/nouislider/pips/).

Property | JSON Key | Default | Description
-------- | -------- | ------- | --------------
Mode     | mode     | `steps` | Determines where to place pips
Values   | values   |         | Additional options for Positions, Count and Values mode. For Count mode provide an integer. For Positions and Values mode provide comma-separated integers.
Stepped  | stepped  | `false` | Match pips with slider values
Density  | density  | `1`     | Number of pips in one percent of the slider range
Format   | format   | `true`  | Show pip values in the same format as slider format

## Examples
### Basic slider with four pips matching slider values

```
{
    "maxValue": "2018-03-30",
    "minValue": "2017-09-10",
    "momentFormat": "YYYY-MM-DD",
    "pips": {
        "density": 2,
        "mode": "count",
        "stepped": true,
        "values": "4"
    },
    "widget": "slider"
}
```
