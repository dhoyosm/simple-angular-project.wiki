## Installing Node
todo

## Installing NPM
todo

## Installing Angular
todo

## Installing Grunt
Execute the following command (For Mac and Linux use sudo):

`npm install -g grunt-cli`

This will install the Grunt CLI globally so that it can be used in all projects.

From the project folder run (For Mac and Linux use sudo):

`npm install grunt --save-dev`

This command will install local per-project Grunt to use within your project, based on _package.json_ file.

Install the following modules to be used to clean and copy the distribution folder:

`npm install grunt-contrib-copy --save-dev`

`npm install grunt-contrib-clean --save-dev`

Install tje following modules to prepare the distribution folder:

`npm install grunt-contrib-concat --save-dev`

`npm install grunt-contrib-cssmin --save-dev`

`npm install grunt-contrib-uglify --save-dev`

`npm install grunt-filerev --save-dev`

`npm install grunt-usemin --save-dev`

### JSHint Task

Include the Grunt modules by running the following commands (For Mac and Linux use sudo):

`npm install grunt-contrib-jshint --save-dev`

`npm install jshint-stylish --save-dev`

`npm install time-grunt --save-dev`

`npm install jit-grunt --save-dev`

Run grunt to execute the jshint task and generate output

`grunt`

## Watch, Connect and Serve Tasks

The final step is to use the Grunt modules watch, connect and watch, to spin up a web server and keep a watch on the files and automatically reload the browser when any of the watched files are updated. To do this, install the following grunt modules:

`npm install grunt-contrib-watch --save-dev`

`npm install grunt-contrib-connect --save-dev`

The configurations for the server are found on the _Gruntfile.js_ file.

After this, you can run

`grunt serve`

to build and run the project. Since _watch_ is being used, any changes on the app will result on the automatic build and reload of the project.

## Unit Testing

Test configurations are set on the file _karma.conf.js_ found on the _test_ folder

Unit tests are located at _test/controllers_

Setting up Jasmine

    npm install jasmine-core --save-dev

Setting up Karma

    npm install karma-cli -g

Setting up karma-jasmine plugin to use them together

    npm install karma-jasmine --save-dev

Setting up PhantomJS and Karma for Chrome to run tests (other browsers need different launchers)

    npm install phantomjs karma-phantomjs-launcher karma-chrome-launcher --save-dev

Installing ngMock for Angular mocks

    bower install angular-mocks -S

To start the tests, from the _test_ folder run

    karma start karma.conf.js

## E2E Test Environment

Set up the protractor tool globally for use in e2e testing, it also installs webdriver-manager

     npm install protractor -g

Then, update your web drivers by typing:

    webdriver-manager update

Start server with

    gulp watch


## DB: Json-server

To test the communication to a repository, there is a file in the folder **json-server** called db.json with the json objects that are going to be served to the app. Json-server can be installed for this purpose.

To install json-server globally run

`npm install json-server -g`

Move to the **json-server** folder type the following command to start the server

`json-server --watch db.json`

This should start up the server on port 3000. The data can be access using the following url's

    http://localhost:3000/
    http://localhost:3000/dishes
    http://localhost:3000/promotions
    http://localhost:3000/leadership
    http://localhost:3000/feedback

Shut down the server by typing **ctrl-C** in the terminal window