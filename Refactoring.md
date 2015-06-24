# This page describes a proposal for refactoring of language plugins and system initialization

Currently beaker and its language and output display plugins are very entangled. For the next version we want to streamline the architecture and allow easier extensibility of the platform as well as simplify the use of 3rd party plugin.

### beaker package manager

The new beaker will provide a package and versioning manager, accessible from the control panel page. The tool will:
* inform the user if a new version of beaker is available
* list currently installed language plugins (and their version)
* list available language plugins (and their version) and allow for download and install/update
* list currently installed language plugins extensions (and their version)
* list available language plugins extensions (and their version) and allow for download and install/update
* list currently installed output displays (and their version)
* list available output displays (and their version) and allow for download and install/update
* access each language plugin option panel and configure its parameters
* access each language plugin extension option panel and configure its parameters
* access each loutput display option panel and configure its parameters

After download and install/update a beaker restart is required.

### .beaker directory

We'll use the '.beaker' directory to store all information about the plugins and extensions installed and usable by the user:

    .beaker / v2 /
                  plugins /
                            evaluators /
                                         jvm
                                         groovy
                                         R
                                         ....
                            outputdisplay /
                                            ....
                  extensions /
                            evaluators /
                                         jvm
                                         R
                                         ....

The 'plugins/evaluator' directory will contain one subdirectory for each supported language. This can be a link to the system installed language plugin that comes with beaker or can be downloaded and extracted automatically by the beaker package manager.

The 'plugins/outputdisplay' subdirectory will contain javascript files loaded at system startup. These can be links to files in the system installed beaker directory or can be downloaded and extracted automatically via the beaker package manager.

The 'plugins/evaluator' directory will contain one subdirectory for each supported language that has extensions. Inside these there are files that are loaded as extensions; these files can be a link to the system installed language plugin extension that comes with beaker or can be downloaded and extracted automatically by the beaker package manager.

### beaker distribution package

We are going to distribute beaker arranged in a similar directory tree as the '.beaker', thus splitting each evaluator plugin and their dependencies in separate directories.

    path_to_beaker /
                   base/
                   plugins /
                           evaluators /
                                      jvm
                                      groovy
                                      R
                                      ....
                           outputdisplay /
                                         ....
                   extensions /
                              evaluators /
                                         jvm
                                         R
                                         ....


### evaluator plugin subdirectory

Evaluator plugins are used to provide a programming language implementation (or provide common support for a class of programming languages, such as JVM based, which will then be implemented in a specific evaluator plugin).
Each evaluator plugin subdirectory contains a JSON file 'module.json' that describes the plugin. This contains a top level object that specifies:
* plugin (internal) name
* version
* release date
* platform (one or more of Mac, Win, Linux)
* type - this can be 'evaluator' or 'skeleton', with the latter specifies something that does not implement a language but rather is used as a dependency by other plugins.
* dependencies - list of other plugin names (and optional minimum version); one special dependency is 'beaker' which is used to specify a minimum beaker version
* language name
* language icon style - this includes colors, short name, etc.
* description
* link to user documentation
* name of shell script or other mechanism to verify dependencies
* name of command to start on the backend 
* code mirror mode or custom code mirror style file
* list of support JavaScript (in the same directory)
* list of requires JavaScript files (in the same directory)
* list of language specific files to provide to initialization function (in the same directory)
* list of configuration parameters, each is an object with:
    * parameter name
    * parameter description
    * parameter type (string, integer, boolean, enum)
    * parameter default value
* package manager interface ? TBD

See [example evaluator plugin descriptor](example-evaluator-plugin-descriptor).

### evaluator extension subdirectory

Evaluator extensions are used to provide further functionalities for a language plugin, for example to add datatypes, external libraries and/or auto translation for specific data types.
Each evaluator extension subdirectory contains a JSON file 'module.json' that describes the extension. This contains a top level object that specifies:
* extension (internal) name
* version
* platform (one or more of Mac, Win, Linux)
* plugin (internal) name (for which it is intended)
* plugin  version (for which it is intended)
* release date
* dependencies - list of other extension names (and optional minimum version)
* description
* link to user documentation
* list of support JavaScript (in the same directory)
* list of requires JavaScript files (in the same directory)
* list of language specific files to execute at initialization time (in the same directory)
* list of configuration parameters, each is an object with:
    * parameter name
    * parameter description
    * parameter type (string, integer, boolean, enum)
    * parameter default value

See [example evaluator extension descriptor](example-evaluator-extension-descriptor).

### output display subdirectory

Output display are used to provide advanced visualization.
Each output display subdirectory contains a JSON file 'module.json' that describes the output display. This contains a top level object that specifies:
* output display (internal) name
* version
* supported datatype type
* platform (one or more of Mac, Win, Linux)
* release date
* description
* link to user documentation
* list of support JavaScript (in the same directory)
* list of requires JavaScript files (in the same directory)
* list of configuration parameters, each is an object with:
    * parameter name
    * parameter description
    * parameter type (string, integer, boolean, enum)
    * parameter default value

See [example output display descriptor](example-output-display-descriptor).

### beaker startup procedure

When beaker is started it will:

1. if '.beaker/v2' does not exist:
    1. create it

    2. link all language plugins, extensions and output display distributed with the product

2. if '.beaker/v2' does exist:

    1. examine each 'plugins/evaluator' and compare its version with the system installed one and eventually update it.

    2. examine each 'plugins/outputdisplay' and compare its version with the system installed one and eventually update it.

    3. examine each 'extensions/evaluators' and compare its version with the system installed one and eventually update it.

    4. look for languages, extensions and output display not linked and add them to the directory structure

3. build a list of all JavaScript files that should be loaded by the browser, this includes output displays, language plugin support files, code mirror style files, etc.

4. build a list of all JavaScript files that should be added via require.js (added to the main.js file)

### beaker update server

The update server is responsible for storing and delivering the evaluator plugin and any other data. It exposes the following REST entry points:
* GET /plugins/evaluators  -> returns a list of available evaluator plugins (returns the module.json for each one)
* GET /plugins/evaluators/name -> returns a zip file containing the specified plugin
* GET /plugins/outputdisplay  -> returns a list of available output display (returns the module.json for each one)
* GET /plugins/outputdisplay/name -> returns a zip file containing the specified output display
* GET /extensions/evaluators  -> returns a list of available evaluator plugin extensions (returns the module.json for each one)
* GET /extensions/evaluators/name -> returns a zip file containing the specified evaluator  plugin extensions
