# Support Real-time data

* http://www.ankhor.com/en/
* http://www.reactive-streams.org/
* http://www.dadisp.com/
* http://noflojs.org/
* http://noflojs.org/noflo-ui/
* https://github.com/kuujo/vertigo
* http://verticleflow.partypeer.de/ui/
* http://verticleflow.partypeer.de/
* http://www.nextflow.io/
* http://en.wikipedia.org/wiki/Dataflow_programming
* http://en.wikipedia.org/wiki/Flow-based_programming
* Also some features from Scientific Workflow Systems (http://en.wikipedia.org/wiki/Scientific_workflow_system) can be borrowed

# Support Live Books
* http://www.wolfram.com/cdf/
* https://www.gitbook.io/
* https://github.com/mbutterick/pollen

# Auto Generate Backends for JVM, .NET CLI, LLVM IR
Also it might be worthwhile exploring how to generate backends automatically for languages targeting the JVM, CLI and LLVM IR. This would help support many more languages without explicitly having to write the back end.

# Make this Embeddable Framework so it can be Use in Other Projects
Following is an example give some ideas on functionality on how this can be achieved.
 * http://www.uberfireframework.org/

Since you support HTML5, Mark Down and LaTeX perhaps this can also serve like a CMS which can be embedded into a larger framework.

Also another use case would be that can a you want to use the computing cell or rendering functionality in an application.

# Improved Processing of HFT data
The main concerns here:
 1. GC Pause and gitter
 2. Latency and speed
 3. Inter cell data transfer and serialization performance
 4. System stability and ability to handle bursts in data arriving at a higher frequency and volume (Able to process few GB of streaming data per second at least.)

# Support for Big Data processing systems
* https://mahout.apache.org/
* http://www.elasticsearch.org/
* http://www.flexsearch.net/
* http://0xdata.com/
* http://spark.apache.org/
* http://stratosphere.eu/

# Support in Grid Computing systems
Support cell evaluation to be calculated on grid computing system. Support multiple Grid computing systems.

# Easy download and installation
May be through an installer, conda, easy_install, and / or pip.

# Documentation
Currently very thin

# Rendering
To be able to easily embed the functionality within application the rendering can be as components. Also the retain ability to change the renderer (I believe this is there in IPython). Also for HTML rendering make it so that it can be used from different web servers.

# Install and Launch
[Improving the install and launch process](https://github.com/twosigma/beaker-notebook/wiki/Improving-the-install-and-launch-process)