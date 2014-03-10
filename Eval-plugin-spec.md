This page will spec out the Eval plugin

#User-facing requirements for a new plugin
* Syntax highlighting
* Autocomplete 
* Errors are shown with the red error display
* Provide feedback when a cell is evaluating (show the times)
* Support the stop button for cancellation
* Use a background color for the cell to distinguish it
* When the same plugin is loaded in multiple notebooks, each one should have a separate namespace
* If there is an error loading the plugin, display it in the UI