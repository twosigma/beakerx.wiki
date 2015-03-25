Beaker language plugin exchange data using a JSON format. Code cells can 'pass' data to another cell using two mechanisms:

1. Return a value. When the cell evaluation is triggered by the use of `evaluate()` or `evaluateCode()` its return value becomes available to the cell that started it.

1. Use the Beaker notebook namespace. Each code cell can use a language specific 'beaker object' implementation. This object provides access to a number of functions and users can set and get named variables, thus using it as a global notebook environment.

Auto Translation supports a number of data types. The first are 5 basic types:

1. integers. These use the standard JSON representation for integers and are meant to contain any integer size.

1. floating point numbers. These use the standard JSON representation for floats and are meant to contain both float and double.

1. boolean. These use the standard JSON representation.

1. strings. These use the standard JSON representation. Strings are encoded in utf-8.

1. datetime. This type encodes a date and time, roughly equivalent to Java Date, R POSIXct or Python datetime. Language plugins should translate it to a UNIX timestamp and output the following JSON object: `{ type: 'Date', timestamp: 666 }`

Auto translation supports also the following advanced data types:

2. Data Frame, equivalent to Python pandas and R data.frame. To translate this type the following JSON object is used: `{ type: 'TableDisplay', subtype: 'TableDisplay', columnNames: [...], types: [...], values: [...] }`. The field `columnNames` contains a vector of `n` strings encoding the names of the columns; the field `types` contains a vector of `n` strings encoding the (basic) types for each column; finally `values` is a `m` by `n` matrix which contains the `m` rows of the data frame.

2. List or array of dictionaries containing only basic types. This (for convenience) is visually rendered as a sort of data frame, but the auto translation support layer ensure that the original type structure is reconstructed in each language specific way. The information is encoded in the following JSON object: `{ type: 'TableDisplay', subtype: 'ListOfMaps', columnNames: [...], types: [...], values: [...] }`. The field `columnNames` contains a vector of `n` strings encoding the names of the columns; the field `types` contains a vector of `n` strings encoding the (basic) types for each column; finally `values` is a `m` by `n` matrix which contains the `m` rows of the data frame. Data points that are not present in the original data structure are represented as `null`.

2. [basictyp]				[...]

2. [basictyp][basictyp]	{ type: 'TableDisplay', subtype: 'Matrix', columnNames: ['c0','c1',...], types: [...], values: [...] }

2. [objects][objects]		[...][...]

2. [obj][obj][obj]..		[...][...][...]...

2. dict (basictyp)		{ type: 'TableDisplay', subtype: 'Dictionary', columnNames: ['Key','Value'], values: [...] }

2. Plot					{ type: 'Plot', .... }

2. Image					{ type: 'ImageIcon', .... }

2. OutputContainer		{ type: 'OutputContainer', items: [...] }

2. BeakerCodeCell			{ type: 'BeakerCodeCell', .... }

2. dict					{ key: val, ... }

2. [dict]					[ { ... }, ... ]

