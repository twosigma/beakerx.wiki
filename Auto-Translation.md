Beaker language plugin exchange data using a JSON format. Code cells can 'pass' data to another cell using two mechanisms:
1. Return a value. When the cell evaluation is triggered by the use of `evaluate()` or `evaluateCode()` its return value becomes available to the cell that started it.
1. Use the Beaker notebook namespace. Each code cell can use a language specific 'beaker object' implementation. This object provides access to a number of functions and users can set and get named variables, thus using it as a global notebook environment.

Auto Translation supports a number of data types:

1. integers. These use the standard JSON representation for integers and are meant to contain any integer size.
1. floating point numbers. These use the standard JSON representation for floats and are meant to contain both float and double.
1. boolean. These use the standard JSON representation.
1. strings. These use the standard JSON representation. Strings are encoded in utf-8.
1. datetime. This type encodes a date and time, roughly equivalent to Java Date, R POSIXct or Python datetime. Language plugins should translate it to a UNIX timestamp and output the following JSON object: `{ type: 'Date', timestamp: 666 }`
5 - data frame				{ type: 'TableDisplay', subtype: 'TableDisplay', columnNames: [...], types: [...], values: [...] }
6 - [dict basictyp]			{ type: 'TableDisplay', subtype: 'ListOfMaps', columnNames: [...], types: [...], values: [...] }
7 - [basictyp]				[...]
8 - [basictyp][basictyp]	{ type: 'TableDisplay', subtype: 'Matrix', columnNames: ['c0','c1',...], types: [...], values: [...] }
9 - [objects][objects]		[...][...]
10 - [obj][obj][obj]..		[...][...][...]...
11 - dict (basictyp)		{ type: 'TableDisplay', subtype: 'Dictionary', columnNames: ['Key','Value'], values: [...] }
12 - Plot					{ type: 'Plot', .... }
13 - Image					{ type: 'ImageIcon', .... }
14 - OutputContainer		{ type: 'OutputContainer', items: [...] }
15 - BeakerCodeCell			{ type: 'BeakerCodeCell', .... }
16 - dict					{ key: val, ... }
17 - [dict]					[ { ... }, ... ]
