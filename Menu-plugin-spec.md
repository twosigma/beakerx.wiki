Each menu item has:

| Field | Type | what |
|:------------- |:-----|:-----|
| name | string or function that returns a string | name to be shown | 
| tooltip | string | text for mouse over tooltip |
| action | function | function to be called when clicked |
| items | array or function that returns an array | sub-menu items |
| type | string | possible values: "divider", "submenu" |
| isChecked | boolean or function that returns a boolean | | 
| disabled | boolean or function that returns a boolean | |
| submenu | string | the parent menu |
| priority | number | if item has same name, the one with higher priority replaces the one with lower, if the priorities are the same, the later overrides. Default priority is 0 |
| autoReduce | Boolean | for parent item of submenu only, if there is only one item in the sub-menu, eliminate this and move the sub-menu item up |
| reduced name | Boolean | if parent item is reduced. optional. the reduced name will be used as item name |

example:
https://github.com/twosigma/beaker-notebook/blob/master/core/src/main/web/plugin/menu/notebook.js
