The configuration beaker uses comes from 2 places:

1. [beaker.conf.json](https://github.com/twosigma/beaker-notebook/blob/master/core/config/beaker.conf.json) in the install directory.
2. a beaker.pref.json file in the `.beaker` directory.

At run time, when beaker server starts, configuration will be generated from both. The settings in `beaker.conf.json` will be treated as the default, and what come out of `beaker.pref.json` will override the default. 

Essentially, the merging is something like the following:
* If a setting is missing or is null in the beaker.pref, then the setting in beaker.conf is used.
* If a setting if an array, then the array in the beaker.pref will be appended to the array specified in beaker.conf. Additionally, each element in an array that is prefixed with `_remove-` in beaker.pref will be removed from the final result.

For example,
in _beaker.conf.json_:
```
{
  "notebook-cell-menu-plugins": ["A", "B", "C"]
}
```
in _beaker.pref.json_:
```
{
  "notebook-cell-menu-plugins": ["D"],
  "_remove-notebook-cell-menu-plugins": ["B"]
}
```
then the final config value for "cell-menu-plugin" is going to be `["A", "C", "D"]`.

### Plugin Types

There are four different kinds of javascript that can be loaded during initialization:
* init
* control-panel-menu-plugins
* notebook-app-menu-plugins
* notebook-cell-menu-plugins

### How to Add a File

???
