Beaker language plugins exchange data using a JSON format. Code cells can 'pass' data to another cell using two mechanisms:

1. Return a value. When the cell evaluation is triggered by the use of `evaluate()` or `evaluateCode()` its return value becomes available to the cell that started it.

1. Use the Beaker notebook namespace. Each code cell can use a language specific 'beaker object' implementation. This object provides access to a number of functions and users can set and get named variables, thus using it as a global notebook environment.

Auto Translation supports a number of data types. The first are 5 basic types:

1. integers. These use the standard JSON representation for integers and are meant to contain any integer size.

1. floating point numbers. These use the standard JSON representation for floats and are meant to contain both float and double.

1. boolean. These use the standard JSON representation.

1. strings. These use the standard JSON representation. Strings are encoded in utf-8.

1. datetime. This type encodes a date and time, roughly equivalent to Java Date, R POSIXct or Python datetime. Language plugins should translate it to a UNIX timestamp and output the following JSON object:
`{ type: 'Date', timestamp: 666, tz: 'GMT' }` where `tz` is optional and defaults to `GMT`.

Auto translation supports also the following advanced data types:

2. Data Frame, equivalent to Python pandas and R data.frame. To translate this type the following JSON object is used: `{ type: 'TableDisplay', subtype: 'TableDisplay', columnNames: [...], types: [...], values: [...] }`. The field `columnNames` contains a vector of `n` strings encoding the names of the columns; the field `types` contains a vector of `n` strings encoding the (basic) types for each column; finally `values` is a `m` by `n` matrix which contains the `m` rows of the data frame.

2. List or array of dictionaries containing only basic types. This (for convenience) is visually rendered as a sort of data frame, but the auto translation support layer ensure that the original type structure is reconstructed in each language specific way. The information is encoded in the following JSON object: `{ type: 'TableDisplay', subtype: 'ListOfMaps', columnNames: [...], types: [...], values: [...] }`. The field `columnNames` contains a vector of `n` strings encoding the names of the columns; the field `types` contains a vector of `n` strings encoding the (basic) types for each column; finally `values` is a `m` by `n` matrix which contains the `m` rows of the data frame. Data points that are not present in the original data structure are represented as `null`.

2. List or array of basic types. This is represented as a standard JSON array.

2. Two dimensional list or array (or a matrix in languages that support the type) of basic types. The information is encoded in the following JSON object: `{ type: 'TableDisplay', subtype: 'Matrix', columnNames: ['c0','c1',...], types: [...], values: [...] }`. The field `types` contains a vector of `n` strings encoding the (basic) types for each column; finally `values` is a `m` by `n` matrix which contains the `m` rows of the data frame.

2. N-dimensional list or array of any supported type. This is represented using JSON arrays and expanding the individual object using these serialization rules.

2. Dictionary or hash table containing only basic types. This is encoded in the following JSON object: `{ type: 'TableDisplay', subtype: 'Dictionary', columnNames: ['Key','Value'], values: [...] }`, where the field `values` contains a `n` rows `2` column matrix of key and value pairs.

2. Beaker plots	are represented using the JSON object `{ type: 'Plot', .... }`; supported fields are documented in the [Plot JSON Specification](Plot-JSON-Specification) page.

2. Beaker Image	is serialized in the JSON object `{ type: 'ImageIcon', width: WWW, height: HHH, imageData: '...' }` where `width` contains the image width in pixels, `height` contains the image height in pixels and `imageData` contains a string encoded pixel data in PNG format.

2. OutputContainer is used to display multiple output from a cell. It is serialized in the JSON object: `{ type: 'OutputContainer', items: [...] }`, where `items` is a JSON array of other objects serialized according to these rules.

2. BeakerCodeCell is returned by the `getCodeCells()` function and represents the data in a specific cell. It is represented by the JSON object:	`{ type: 'BeakerCodeCell', cellId='...', evaluatorId='...', code='...', output=..., tags='...' }`. The field `cellId` is a string containing the cell name; `evaluatorId` is a string containing the name of language plugin for the cell; `code` encodes the actual source code; `tags` is a string containing space separated cell tags; `output` is a JSON object that represents the cell output.

2. Dictionary or hash table containing any data type is encoded in a JSON object where field names are dictionary keys.
