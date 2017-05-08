### Example JSON descriptor for JVM module

    {
      plugin-name: 'jvm',
      version: '1.0',
      author: 'Davide Pasetto'
      release-date:  '20150624',
      platform:  ['Mac', 'Win', 'Linux'],
      type: 'skeleton',
      dependencies: [ 'beaker@2.0' ],
      description: 'Skeleton for every JVM based evaluator plugin',
      verification: { Mac: 'checkForJava.sh', Linux: 'checkForJava.sh', Win: 'checkForJava.cmd' },
      support-js: ['jvm.js'],
      classpath: ['lib/jvm.jar']
    }


### Example JSON descriptor for Groovy evaluator plugin

    {
      plugin-name: 'groovy',
      version: '1.0',
      author: 'Davide Pasetto'
      release-date: '20150624',
      platform:  ['Mac', 'Win', 'Linux'],
      type: 'evaluator',
      dependencies: [ 'beaker@2.0','jvm@1.0' ],
      language-name: 'Groovy',
      language icon style:  { bgColor: "#6497A9", fgColor: "#FFFFFF", borderColor: "", shortName: "Gv" },
      description: 'Groovy language evaluator plugin',
      user-documentation: 'http://www.beakernotebook.com/',
      verification: { Mac: 'checkForGroovy.sh', Linux: 'checkForGroovy.sh', Win: 'checkForGroovy.cmd' },
      start: { Mac: 'startGroovy.sh', Linux: 'startGroovy.sh', Win: 'startGroovy.cmd' },
      editor: 'groovy',
      support-js: ['groovy.js'],
      require-js: [],
      init-files: [],
      config: [
        {
          name: 'multiProcess':
          description: 'Start one process per open notebook',
          type: 'boolean',
          default: 'false'
        },
        {
          name: 'memorySize':
          description: 'Size of JVM core',
          type: 'string',
          default: '4G'
        }
      ],
      classpath: ['lib/groovy.jar']
    }

### dependency verification

For each plugin we execute the 'verification' command for the platform we are running on. The command line argument provided are:
* `--installDir path` directory where beaker is installed
* `--dotBeakerDir path` directory where `.beaker` is
* `--moduleDir path` directory where this module is located
* `--parentModule path` path to the directory where a parent module is inside `.beaker`; this option can be present multiple time and the ordering is a breadth first visit of the dependency tree

Verification is done descending the dependency tree. For the above example the commands to be executed are:

    ~/.beaker/v2/plugins/evaluators/jvm-1.0/checkForJava.sh    \
        --moduleDir ~/.beaker/v2/plugins/evaluators/jvm-1.0/   \
        --installDir /opt/beaker/ --dotBeakerDir ~/.beaker/v2/
    
    ~/.beaker/v2/plugins/evaluators/groovy/checkForGroovy.sh      \
        --moduleDir ~/.beaker/v2/plugins/evaluators/groovy-1.0/   \
        --installDir /opt/beaker/ --dotBeakerDir ~/.beaker/v2/    \
        --parentModule ~/.beaker/v2/plugins/evaluators/jvm-1.0/

The verification command should output on the stdin the string `OK` or an error message string that is displayed to the user.

### JavaScript file loading

According to the above example, the JavaScript files to be loaded (in order) will be:

    ~/.beaker/v2/plugins/evaluators/jvm-1.0/jvm.js
    ~/.beaker/v2/plugins/evaluators/groovy-1.0/groovy.js

While the requirejs file list will be empty.

### plugin startup

When we want to start a plugin we execute the 'start' command for the platform we are running on. The command line argument provided are:
* `--port num` port to listen on
* `--installDir path` directory where beaker is installed
* `--dotBeakerDir path` directory where `.beaker` is
* `--parentModule path` path to the directory where a parent module is inside .beaker; this option can be present multiple time and the ordering is a breadth first visit of the dependency tree
* `--extensionModule path` path to the directory where n extension module is inside .beaker; this option can be present multiple time and the ordering is a breadth first visit of the dependency tree
* `--param name=value` this represents a configuration parameter assignment and can be present multiple times; this collects all parameters from all dependent modules and extensions and the ordering is a breadth first visit of the dependency tree, with extensions first