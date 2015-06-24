# Example JSON descriptor for JVM module

    {
      plugin-name: 'jvm',
      version: '1.0',
      release-date:  '20150624',
      platform:  ['Mac', 'Win', 'Linux'],
      type: 'skeleton',
      dependencies: [],
      description: 'Skeleton for every JVM based evaluator plugin',
      verification: { Mac: 'checkForJava.sh', Linux: 'checkForJava.sh', Win: 'checkForJava.cmd' },
    }


# Example JSON descriptor for Groovy evaluator plugin

    {
      plugin-name: 'groovy',
      version: '1.0',
      release-date: '20150624',
      platform:  ['Mac', 'Win', 'Linux'],
      type: 'plugin',
      dependencies: ['jvm@1.0'],
      language-name: 'Groovy',
      language icon style:  { bgColor: "#6497A9", fgColor: "#FFFFFF", borderColor: "", shortName: "Gv" },
      description: 'Groovy language evaluator plugin',
      user-documentation: 'http://www.beakernotebook.com/',
      start: { Mac: 'startGroovy.sh', Linux: 'startGroovy.sh', Win: 'startGroovy.cmd' },
      editor: 'groovy',
      support-js: ['groovy.js'],
      requirejs: [],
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
      ]
    }

