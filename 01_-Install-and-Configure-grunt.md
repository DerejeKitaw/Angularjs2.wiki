## How to setup ASP.NET for Angular
## 
1)Install dependecies
New Item->Add->Client-Side->NPM configuration file->pacage.json

`{
	"version": "1.0.0",
	"name": "ASP.NET",
	"private": true,
  "devDependencies": {
    "grunt": "^0.4.5",
    "grunt-contrib-uglify": "^0.11.1",
    "grunt-contrib-watch": "^0.6.1",
    "bower": "^1.7.7"
  }
}
`
2)Configure gulpfile
`/*
This file in the main entry point for defining grunt tasks and using grunt plugins.
Click here to learn more. http://go.microsoft.com/fwlink/?LinkID=513275&clcid=0x409
*/
module.exports = function (grunt) {

    grunt.loadNpmTasks("grunt-contrib-uglify");
    grunt.loadNpmTasks("grunt-contrib-watch");

    grunt.initConfig({
        uglify: {
            my_target: {
                files: {
                    'wwwroot/app.js': ["scripts/app.js", "scripts/**/*.js"]
                }
            }
        },
        watch: {
            scripts: {
                files: ["scripts/**/*.js"],
                tasks:["uglify"]
            }
        }
    });
    grunt.registerTask("default", ["uglify", "watch"]);
    

};`

3) Run gulp

View->Other Windows->Task Runner Explorer->(ctrl+Alt+Bkspace)
Refresh and right click and run. 

Now grunt is installed -Configured - and watching our script for us.
