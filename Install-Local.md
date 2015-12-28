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