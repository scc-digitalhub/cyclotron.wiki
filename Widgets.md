# Time Slider
The Time Slider widget wraps [noUiSlider](https://refreshless.com/nouislider/) JavaScript range slider. The following table illustrates the configuration properties available (required properties are marked in **bold**).

Name                    | JSON Key       | Default                | Description
----------------------- | -------------- | ---------------------- | --------------
**Minimum date-time**   | **minValue**   |                        | Starting value of the slider in the same format as *momentFormat*
**Maximum date-time**   | **maxValue**   |                        | Ending value of the slider in the same format as *momentFormat*
Date-time Format        | momentFormat   | `YYYY-MM-DD HH:mm`     | Any valid [moment.js](https://momentjs.com/docs/#/displaying/format/) format
Step                    | step           | `1`                    | Number of time units (e.g. days) between slider values
Direction               | direction      | `ltr`                  | Left-to-right or right-to-left
Orientation             | orientation    | `horizontal`           | Horizontal or vertical slider
Player                  | player         |                        | Play/pause button for automatic sliding (more details [below](https://github.com/smartcommunitylab/cyclotron/wiki/Widgets/_edit#player))
Time Unit               | timeUnit       | `days`                 | Each slider value corresponds to a minute, hour, day or month
Pips                    | pips           |                        | Scale/points shown near the slider (more details [below](https://github.com/smartcommunitylab/cyclotron/wiki/Widgets/_edit#pips))
Tooltips                | tooltips       | `false`                | Show tooltips
Show Two Handles        | twoHandles     | `false`                | Show two handles instead of one. In this case automatic sliding cannot be used. The handles will be placed at the first and last steps unless you specify a different position with Initial Handle Position.
Initial Handle Position | handlePosition | `minValue[, maxValue]` | Initial position of the handle, in the same format as *momentFormat*. If the slider has two handles, use two comma-separated values. Inline JavaScript can also be used, e.g. "${Cyclotron.parameters.handlePos}".
Specific Events         | specificEvents |                        | Array of parameters (defined beforehand in the Parameters section of the dashboard) and widget events that can trigger their change (more details [below](https://github.com/smartcommunitylab/cyclotron/wiki/Widgets/_edit#specific-events)).

### Player

### Pips

### Specific Events

# OpenLayers Map

# Google Charts
