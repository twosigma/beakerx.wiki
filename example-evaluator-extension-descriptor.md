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
     js-init: [ 'addSerializer.js' ],
    }

and the file 'addSerializer.js' will contains something like:

XXXX