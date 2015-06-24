### an example extension for JVM based languages

    {
     extension-name: 'sparkConfig',
     version: '1.0',
     platform: ['Mac', 'Win', 'Linux'],
     target-plugin: 'jvm',
     target-version: '1.0',
     release-date: '20150624',
     dependencies: [],
     description: 'Provides serialization support for Apache Spark Config',
     init: [ 'sparkConfigExtension.init' ],
    }

where 'sparkConfigExtension' is a class defined in a jar file in the (dynamically built) path and 'init' is a static method of the class.
