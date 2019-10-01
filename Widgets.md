# Time Slider
The Time Slider widget wraps [noUiSlider](https://refreshless.com/nouislider/) JavaScript range slider. The following table illustrates the configuration properties available (required properties are marked in **bold**).

Name                    | JSON Key       | Default          | Description
----------------------- | -------------- | ---------------- | --------------
**Minimum date-time**   | **minValue**   |                  | Starting value of the slider
**Maximum date-time**   | **maxValue**   |                  | Ending value of the slider
Date-time Format        | momentFormat   | YYYY-MM-DD HH:mm | Any valid [moment.js](https://momentjs.com/docs/#/displaying/format/) format
Step                    | step           | 1                | Number of time units (e.g. days) between slider values
Direction               | direction      | left-to-right    | Left-to-right or right-to-left
Orientation             | orientation    | horizontal       | Horizontal or vertical slider
Player                  | player         |                  | Play/pause button for automatic sliding
Time Unit               | timeUnit       | days             | Each slider value corresponds to a minute, hour, day or month
Pips                    | pips           |                  | Scale/points shown near the slider
Tooltips                | tooltips       | false            | Show tooltips
Show Two Handles        | twoHandles     | false            | Show two handles instead of one. In this case automatic sliding cannot be used. The handles will be placed at the first and last steps unless you specify a different position with Initial Handle Position.
Initial Handle Position | handlePosition |                  | Initial position of the handle, as a date-time in the same format used for Minimum and Maximum date-time. If the slider has two handles, enter two comma-separated date-times. Inline JavaScript can also be used, e.g. "${Cyclotron.parameters.handlePos}". By default the handle(s) will be positioned at the first (and last) value.
Specific Events         | specificEvents |                  | Array of parameters (defined beforehand in the Parameters section of the dashboard) and widget events that can trigger their change.

# OpenLayers Map

# Google Charts
