This document describes the usage of the Plot OutputDisplay in Beaker. The Plot OutputDisplay accepts a JSON object as the data to render. The following are the expected JSON attributes for Plot.

<a>#</a> **type (required) :**  String

The only accepted value is "Plot" (case sensitive).

<a>#</a> **title :** String

Show the plot with the give title.

<a>#</a> *xLabel :** String

Show the plot with a label for the x-axis.

<a>#</a> **yLabel :** String

Show the plot with a label for the y-axis.

<a>#</a> **xCursor :** Object { style : String, color : String, width : Number }

Show cursor indication for the mouse's x position.
