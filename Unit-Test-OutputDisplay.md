# Let's unit test bkoFoo
To try the example, follow the steps:

git clone from github, (or `git fetch` if you've already cloned)

    git clone https://github.com/twosigma/beaker-notebook
    cd beaker-notebook

switch to the [example-unit-test-output-displays](https://github.com/twosigma/beaker-notebook/tree/example-unit-test-output-displays) branch

    git checkout example-unit-test-output-displays

change directory to core/

    cd core

build beaker, this should automatically install [karma](http://karma-runner.github.io/) and [jasmine](http://jasmine.github.io/) for you

    gradle build -p config/builds/dev/

now, start karma
    
    karma start config/karma.conf.js 

You should see 5 tests passed(SUCCESS).

## What is going on?
Open [src/main/web/js/outputDisplay/bkoFoo.js](https://github.com/twosigma/beaker-notebook/blob/example-unit-test-output-displays/core/src/main/web/js/outputDisplay/bkoFoo.js) and 
[test/unit/main/web/js/outputDisplay/bkoFoo.spec.js](https://github.com/twosigma/beaker-notebook/blob/example-unit-test-output-displays/core/test/unit/main/web/js/outputDisplay/bkoFoo.spec.js) in your editor (or IDE).

Read the code and comments. Try modifying the code, notice karma watches the files and will automatically re-run the tests upon file saving.

## Test your OutputDisplay
You will need to include the files needed in [karma.conf.js](https://github.com/twosigma/beaker-notebook/blob/example-unit-test-output-displays/core/config/karma.conf.js#L24). Also, read the 'Note' section below.
## Note
If you would like to unit test output displays on other branches (e.g. master), see the [comparation](https://github.com/twosigma/beaker-notebook/compare/example-unit-test-output-displays) for a couple things you need to change in the code. Basically, you will need to ensure [some global variables are not set to null](https://github.com/twosigma/beaker-notebook/compare/example-unit-test-output-displays#diff-2dc8ea36393f50dc79529e28b3d8f33fL71) and also [config karma properly](https://github.com/twosigma/beaker-notebook/compare/example-unit-test-output-displays#diff-8a71a5638317cc2ea3a6fc4f9061c15bL14).

