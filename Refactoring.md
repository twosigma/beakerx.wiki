# This page describes a proposal for refactoring of language plugins and system initialization

Currently beaker and its language and output display plugins are very entangled. For the next version we want to streamline the architecture and allow easier extensibility of the platform as well as simplify the development and distribution of 3rd party plugin.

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

After download and install/update or parameter change a beaker restart is required.

### The `.beaker` directory

We'll use the `.beaker` directory to store all information about the plugins and extensions installed and usable by the user:

    .beaker / v2 /
                  plugins /
                          evaluators /
                                     jvm-2.0
                                     groovy-1.4
                                     R-0.4
                                     ....
                          outputdisplays /
                                         pivot-table-1.1
                                         ....
                  extensions /
                             evaluators /
                                        jvm-spark-0.3
                                        R-datatable-1.1
                                        ....

The `plugins/evaluators` directory will contain one subdirectory for each evaluator to add to the supported set. Each evaluator plugin provides either the support for a specific programming language or a (usually not user visible) support for a class of languages (e.g. JVM).

The `plugins/outputdisplays` subdirectory will contain one subdirectory for each output display to be added to the set at system startup. Each output display plugin will provide a visualization option for one or more datatypes.

The `extensions/evaluators` directory will contain one subdirectory for each extension to an evaluator plugin that should be used when starting the associated evaluator plugin. These extensions are meant to expand the capabilities of a specific evaluator plugin (or class of evaluator plugins, such as JVM based languages).

These subdirectories can be a links to the system installed directory that comes with beaker or can be downloaded and extracted automatically by the beaker package manager.


### Beaker distribution package

We are going to distribute beaker arranged in a similar directory tree as the `.beaker` directory, thus splitting each evaluator plugin and their dependencies into separate directories.

    path_to_beaker /
                   base/
                   plugins /
                           evaluators /
                                      jvm-2.0
                                      groovy-1.4
                                      R-0.4
                                      ....
                           outputdisplays /
                                          pivot-table-1.1
                                          ....
                   extensions /
                              evaluators /
                                         jvm-spark-0.3
                                         R-datatable-1.1
                                         ....


### Evaluator plugin subdirectory

Evaluator plugins are used to provide a programming language implementation (or provide common support for a class of programming languages, such as JVM based, which will then be implemented in a specific evaluator plugin).
Each evaluator plugin subdirectory contains a JSON file `module.json` that describes the plugin. This contains a top level object that specifies:
* `plugin-name` a unique identifier for the plugin
* `version` a string denoting the version in dotted format (only digits)
* `release-date` in "YYYYMMDD" format
* `author` the name and contact of the author (e.g. "TwoSigma - davide.pasetto@twosigma.com")
* `licence` a text representation of distribution license (e.g. "GPL" or "BSD")
* `platform` a JSON array containing one or more of `Mac`, `Win` and/or `Linux`
* `type` either `evaluator` or `skeleton`; the latter specifies something that does not implement a language but rather is used as a dependency by other evaluators
* `beaker-version` minimum supported beaker version
* `dependencies` a JSON array of other plugin names (and optional `@` followed by a minimum version)
* `language-name` user visible language name
* `language-style` a JSON object containing:
    * `bgColor`
    * `fgColor`
    * `borderColor`
    * `shortName`
* `description` to be shown to the user by the download manager
* `user-documentation` is a link to user documentation
* `verification` is an object that provides the name of shell script or other mechanism to verify dependencies for each supported platform
* `start` is an object that provides the name of shell script or other mechanism to start the backend for each supported platform
* `editor` a string that represents a code mirror mode
* `editor-file` name of a custom code mirror style file to load (relative path)
* `support-js` JSON array of support JavaScript (relative path)
* `require-js` JSON array JavaScript files to add to require.js configuration (relative path)
* `init-files` JSON array of language specific files that should be evaluated to initialize a new evaluator shell (relative path)
* `configuration` JSON array of configuration parameters, each is an object with:
    * `name`
    * `description`
    * `type` that can be `string`, `integer`, `boolean`, `enum`, `memory-size`
    * `default`
* package manager interface ? TBD

The JSON object can contain other custom parameters.

See [example evaluator plugin descriptor](example-evaluator-plugin-descriptor).

### Evaluator extension subdirectory

Evaluator extensions are used to provide further functionalities for a language plugin, for example to add datatypes, external libraries and/or auto translation for specific data types.
Each evaluator extension subdirectory contains a JSON file 'module.json' that describes the extension. This contains a top level object that specifies:
* `extension-name` an unique identifier for the extension
* `version` a string denoting the version in dotted format (only digits)
* `release-date` in "YYYYMMDD" format
* `author` the name and contact of the author (e.g. "TwoSigma - davide.pasetto@twosigma.com")
* `licence` a text representation of distribution license (e.g. "GPL" or "BSD")
* `platform` a JSON array containing one or more of `Mac`, `Win` and/or `Linux`
* `plugin-name` evaluator plugin name for which it is intended
* `plugin-version` minimum supported version of the evaluator plugin for which it is intended
* `dependencies` a JSON array of other evaluator plugin or extension names (and optional `@` followed by a minimum version)
* `description` to be shown to the user by the download manager
* `user-documentation` is a link to user documentation
* `verification` is an object that provides the name of shell script or other mechanism to verify dependencies for each supported platform
* `support-js` JSON array of support JavaScript (relative path)
* `require-js` JSON array JavaScript files to add to require.js configuration (relative path)
* `init-files` JSON array of language specific files that should be evaluated to initialize a new evaluator shell (relative path)
* `configuration` JSON array of configuration parameters, each is an object with:
    * `name`
    * `description`
    * `type` that can be `string`, `integer`, `boolean`, `enum`, `memory-size`
    * `default`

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