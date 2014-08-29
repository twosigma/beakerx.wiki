This document describes the usage of the Plot OutputDisplay in Beaker. The Plot OutputDisplay accepts a JSON object as the data to render. The following are the expected JSON attributes for Plot.

## Plot Specification
 
<a>#</a> **type (required) :**  _String_

The only accepted value is "Plot" (case sensitive).

<a>#</a> **title :** _String_

Show the plot with the give title.

<a>#</a> **xAxis / yAxis :** Object { type : _String_, label : _String_, base : _Number_ }

Define the plot's x and y axis. The type string selects the scale, and can be one of the following : linear, log, time. If the type is _log_, you may optionally give a base value for the log function, which is default to 10.

<a>#</a> **xCursor / yCursor :** Object { style : _String_, color : _String_, width : _Number_ }

Show cursor indication for the mouse's x / y position.

<a>#</a> **focus :** Object { xl : _Number_, xr : _Number_, yl : _Number_, yr : _Number_ }

The data region to be focused at. The focus will be reset to this object when double click (reset focus event) is triggered.

<a>#</a> **range :** Object { xl : _Number_, xr : _Number_, yl : _Number_, yr : _Number_ }

The range of the data. This controls the interaction boundaries of the plot. Plot will automatically fit the data into the display region, unless this attribute is explicitly set.

<a>#</a> **margin :** Object { bottom : _Number_, top : _Number_, left : _Number_, right : _Number_ }

The margin attribute allows you to specify a margin percentage with respect to the data range for each side of the plot. The margin percentage shall be within [0, 100]. By default, all sides have 5% margin.

<a>#</a> **xType / yType :** _String_

A token identifies the value type of x-axis / y-axis. Supported values are "ordinal" (e.g. number values) and "time" (e.g. for time plot).

<a>#</a> **xScale / yScale :** Object { type : _String_, base : _Number_ }

Specify the scale for the x-axis / y-axis. Supported types are "linear" and "log". If the type is "log", an additional base can be specified. The default base is 10.

<a>#</a> **showLegend :** _Boolean_

Enable/disable the legend box. The default value is _false_.

<a>#</a> **useToolTip :** _Boolean_

Enable/disable the tooltips. The default value is _false_.

<a>#</a> **data (required):** _Array_ [ { group 1 }, { group 2 }, { group 3 }, ...]

The data that is going to be rendered in the plot. The Beaker Plot accepts an array of data groups to be rendered. Each group is a JSON object including some of the following attributes. See data specification below for details.



## Data Specification

Here we give the JSON format for the data groups. Note that not all attributes apply to all rendering types. See "Supported types" for details.

<a>#</a> **type :**  _String_

The rendering type of the data group. The supported values are "line", "bar", "stem", "area", "point", "text", "constline", "constband". If not specified, the default value is "line".

<a>#</a> **legend:**  _String_

The name of the data group to be displayed in the legend box.

<a>#</a> **color :**  _String_

The color that should be applied to all the elements of the group. (Supported types: all)

<a>#</a> **colorOpacity :**  _String_

The color opacity that should be applied to all the elements of the group. Note that this opacity does not affect the outline opacity below. (Supported types: all)

<a>#</a> **outlineColor :** _Number_

The color that should be applied to the outline of the drawing shapes. (Supported types: "bar", "area", "point", "constband")

<a>#</a> **outlineOpacity :** _Number_

The opacity that should be applied to the outline of the drawing shapes. (Supported types: "bar", "area", "point", "constband")

<a>#</a> **outlineWidth :** _Number_

The stroke width that should be applied to the outline of the drawing shapes. (Supported types: "bar", "area", "point", "constband")

<a>#</a> **width :** _Number_

The width that should be applied to all the elements of the group. (Supported types: "line", "bar", "constline")

<a>#</a> **size :** _Number_

The size that should be applied to all the elements of the group. (Supported types: "point")

<a>#</a> **style :**  _String_

The rendering style for the data group. Style has different effect for different rendering types, which are given below. (Supported types: "line", "stem", "point")
* line : "solid", "dash", "dot", "dashdot", "longdash"
* stem : same as line
* point : "rect", "circle", "diamond"

<a>#</a> **interpolation :**  _String_

The interpolation method for rendering consecutive elements. The accepted values are "none", "linear".(Supported types: "line", "area")

<a>#</a> **elements (required):**  _Array_ [ { element 1 }, { element 2 }, { element 3 }, ...]

The elements to be drawn. Each element is a JSON object. See element specification below in details.

 
## Element Specification

Element object specification is similar for different rendering types in most cases. However slight differences exist for different rendering types. See "Supported types" for details.

### Common attributes

<a>#</a> **x :** _Number_

The x coordinate of a element point. (Supported types: all except "constband")

<a>#</a> **y :** _Number_

The y coordinate of a element point. (Supported types: all except "constband")

<a>#</a> **y2 :** _Number_

The second y value of the point. Certain rendering types require / optionally take this value. The value of y2 must satisfy y2 < y.
* stem : Gives the stem height
* bar : Gives the bar height
* river : Gives the river height

<a>#</a> **height :** _Number_

The height of the plotted shapes. (Supported types: "bar", "area")

<a>#</a> **color :** _String_

The color that should be applied to this single element. (Supported types: all)

<a>#</a> **outlineColor :** _String_

The outline color that should be applied to this single element. (Supported types: "bar", "area", "point", "constband")

<a>#</a> **colorOpacity :**  _String_

The color opacity that should be applied to this single element. Note that this opacity does not affect the outline opacity below. (Supported types: all)

<a>#</a> **outlineOpacity :** _Number_

The opacity that should be applied to the outline of this single element. (Supported types: "bar", "area", "point", "constband")

<a>#</a> **outlineWidth :** _Number_

The stroke width that should be applied to the outline of this single element. (Supported types: "bar", "area", "point", "constband")

<a>#</a> **width :** _Number_

The width that should be applied to this single element. (Supported types: "line", "bar", "constline")

<a>#</a> **type :** _String_

The type of the element. (Supported types: "constline", "constband")
* constline : Gives the direction of the constant line. Accepted types are "x" and "y".
* constband : Gives the direction of the constant band. Accepted types are "x" and "y".


### Rendering type specific attributes

<a>#</a> **x1 / y1:** _Number_

The range start of the constant band. "x1", "y1" apply to constant band of type "x", "y" respectively. (Supported types: "constband")

<a>#</a> **x2 / y2:** _Number_

The range end of the constant band. "x2", "y2" apply to constant band of type "x", "y" respectively. (Supported types: "constband")

<a>#</a> **rotate :** _Number_

The rotation degree of the text, in clockwise direction. (Supported types: "text")

<a>#</a> **v :** _String_

The text to be displayed. (Supported types: "text")