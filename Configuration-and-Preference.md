The configuration beaker uses comes from 2 places:

1. [beaker.conf.json](https://github.com/twosigma/beaker-notebook/blob/master/core/config/beaker.conf.json) in the install directory.
2. a beaker.pref.json file in the `~/.beaker/v1/config` directory.

At run time, when beaker server starts, configuration will be generated from both. The settings in `beaker.conf.json` will be treated as the default, and what come out of `beaker.pref.json` will override the default. 

Essentially, the merging is something like the following:
* If a setting is missing or is null in the beaker.pref, then the setting in beaker.conf is used.
* If a setting if an array, then the array in the beaker.pref will be appended to the array specified in beaker.conf. Additionally, each element in an array that is prefixed with `remove--` in beaker.pref will be removed from the final result.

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
  "remove--notebook-cell-menu-plugins": ["B"]
}
```
then the final config value for "notebook-cell-menu-plugin" is going to be `["A", "C", "D"]`.

### UI Plugin Types

There are four different kinds of javascript that can be loaded during initialization:
* init
* control-panel-menu-plugins
* notebook-app-menu-plugins
* notebook-cell-menu-plugins

### Example

One menu that comes with Beaker but is not configured to display is the debug menu.  You can enable it by adding the following line to your prefs file:

    "notebook-app-menu-plugins": ["./plugin/menu/debug.js"]

### How to Add a File

The values in the list are URLs that are loaded by the client.  They can refer to files that are hosted anywhere on the net, or are served from the local filesystem by the Beaker core server.  If you want to add a file you can copy it to the same location as Beaker's native plugins:  `src/main/web/plugin` in the install directory.  The web directory is the root of the server, so a value for "A" above would be "./plugin/menu/file.js" and if you add a new file it would be similar, depending on where in there you put it.

### Language Preferences

You can configure Beaker's language backends with the prefs file with the [language preferences](https://github.com/twosigma/beaker-notebook/wiki/Language-Preferences) section.