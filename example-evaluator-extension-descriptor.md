### an example extension for JVM based languages

    {
     extension-name: 'sparkConfig',
     version: '1.0',
     author: 'Davide Pasetto'
     platform: ['Mac', 'Win', 'Linux'],
     plugin: 'jvm',
     plugin-version: '1.0',
     release-date: '20150624',
     dependencies: [],
     description: 'Provides serialization support for Apache Spark Config',
     classpath: [ 'lib/spark.jar' ],
     class-init: [ 'sparkConfigExtension.init' ]
    }

where 'sparkConfigExtension' is a class defined in a jar file in the (dynamically built) path and 'init' is a static method of the class.

### dependency verification

For each extension we execute the 'verification' command for the platform we are running on. The command line argument provided are:
* `--installDir path` directory where beaker is installed
* `--dotBeakerDir path` directory where `.beaker` is
* `--moduleDir path` directory where this module is located
* `--parentModule path` path to the directory where a parent module is inside `.beaker`; this option can be present multiple time and the ordering is a breadth first visit of the dependency tree

Verification is done descending the dependency tree.
The verification command should output on the stdin the string `OK` or an error message string that is displayed to the user.

