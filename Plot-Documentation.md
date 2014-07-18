This document describes the usage of the Plot OutputDisplay in Beaker. The Plot OutputDisplay accepts a JSON object as the data to render. The following are the expected JSON attributes for Plot.

## Plot Specification
 
<a>#</a> **type (required) :**  _String_

The only accepted value is "Plot" (case sensitive).

<a>#</a> **title :** _String_

Show the plot with the give title.

<a>#</a> **xLabel / yLabel :** _String_

Show the plot with a label for the x-axis / y-axis.

<a>#</a> **xCursor / yCursor :** Object { style : _String_, color : _String_, width : _Number_ }

Show cursor indication for the mouse's x / y position.

<a>#</a> **range :** Object { xmin : _Number_, xmax : _Number_, ymin : _Number_, ymax : _Number_ }

Range specifies the data range, which controls the interaction boundaries of the plot. Plot will automatically fit the data into the display region, unless this attribute is explicitly set.

<a>#</a> **margin :** Object { bottom : _Number_, top : _Number_, left : _Number_, right : _Number_ }

The margin attribute allows you to specify a margin percentage with respect to the data range for each side of the plot. The margin percentage shall be within [0, 100]. By default, all sides have 5% margin.

<a>#</a> **xType / yType :** _String_

A token identifies the value type of x-axis / y-axis. Supported values are "ordinal" (e.g. number values) and "nominal" (e.g. for categories).

<a>#</a> **xScale / yScale :** Object { type : _String_, base : _Number_ }

Specify the scale for the x-axis / y-axis. Supported types are "linear" and "log". If the type is "log", an additional base can be specified. The default base is 10.

<a>#</a> **use_tool_tip :** _Boolean_

Enable/disable the tooltips. The default value is _false_.

<a>#</a> **data :** Array

The data that is going to be rendered in the plot. See below for details.



## Data Specification
 