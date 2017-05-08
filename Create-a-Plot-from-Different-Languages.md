## Create a Plot from Different Languages

You may use the plot by writing code to generate the JSON object that matches the plot's JSON format. You may do this in any langauge of your choice, as long as the following two hold:

* You native language creates the valid JSON object expected by the plot. Usually there are native way in the language to create JSON, e.g. in python you may use json.dumps().
* The object is passed properly to the plot output display. This requires the evaluator plugin of your language to be able to recognized the JSON as a plot object and serialize it correctly. Check the evaluator plugin (document) if possible.

**NOTE** By the time this document is written, changes are needed in the evaluator plugin code to make the following codes work. The resulting JSON can be treated as a plot object if it contains an attribute "type" equal to "Plot" (case sensitive).

### JavaScript

JavaScript plugin may return the plot object as a string. You need to change the plugin to treat the string as a JSON object.

In the javascript.js plugin, you may change the line that turns the output into a string as follows:
```javascript
//modelOutput.result = "" + eval(code)
modelOutput.result = eval(code)
```

After the change you shall be able to pass the plot JSON object to the Beaker Plot as below:

```javascript
var plot = {
	'type': 'Plot',
    'useToolTip': true,
    'showLegend': true,
	'data': [
		{ 
		  'type': 'line',
          'legend': 'our javascript line',
          'color': 'teal',
          'width': 5,
          'elements': [ {'x':1, 'y':10}, {'x':2, 'y':50}, {'x':3, 'y':20}, {'x':4, 'y':40}, {'x':5, 'y':30} ]}
	]
}
plot
```

### Python

The dumps function gives a JSON string. The Python plugin may return the result as a string embedded in the HTML document. You need to change the plugin to parse the HTML and figure out the JSON string, and then treat it as a JSON object.

In the ipython.js plugin, you may fetch the "pre" tag that contains the JSON string and evaluate it as JSON object:

```javascript
var pre = $(elem[0]).find("pre").text();
var obj = eval("(" + eval(pre) + ")");
if (obj.type === "Plot") {
   modelOutput.result = obj;
}
```

Then the python dumps output can be recognized as a JSON plot object and passed to the Beaker Plot.

```python
import json
json.dumps({
	'type': 'Plot',
    'useToolTip': True,
    'showLegend': True,
	'data': [
		{ 
		  'type': 'line',
          'legend': 'our python line',
          'color': 'teal',
          'width': 5,
          'elements': [ {'x':1, 'y':10}, {'x':2, 'y':50}, {'x':3, 'y':20}, {'x':4, 'y':40}, {'x':5, 'y':30} ]}
	]
})
```