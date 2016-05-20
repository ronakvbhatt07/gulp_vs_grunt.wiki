Welcome to the **Gulp Vs Grunt** wiki!

I am here to give you the basic difference between Gulp and Grunt. 

Before we get difference let me give you brief idea about what actually they are.

###Grunt###

Grunt is a task-based command line build tool for JavaScript projects. It is written on the top of **Node.js**. It can be used to perform things like _concatenation, minification, linting_ etc, anything that can be turned into a scripted task. 

###Gulp###

Gulp is a task/build runner for development. It allows you to do a lot of stuff within your development workflow. You can compile sass files, uglify and compress js files and much more.

###Difference between Grunt and Gulp###

* Grunt focuses on configurations, while Gulp focuses on code. 
* Grunt was built around a set of built-in and commonly used tasks, while gulp came around with the idea of enforcing nothing but how community-developed micro-tasks should connect to eachother.
* Grunt is a **Node.js** based task-runner while Gulp is a task-runner which uses **Node.js**.
* Grunt plug-ins often perform multiple tasks; Gulp plug-ins are designed to do one thing only.
* Grunt requires plug-ins for basic functionality such as file watching; Gulp has them built-in.
* Grunt uses JSON-like data configuration files; Gulp uses leaner, simpler JavaScript code.
* In Grunt , every task is an array of different plugin configurations that can be executed in sequential manner. Sample **gruntfile.js :**
         
            grunt.initConfig({
               clean: {
                  src: ['build/app.js', 'build/vendor.js']
               },
  
              copy: {
                files: [{
                   src: 'build/app.js',
                   dest: 'build/dist/app.js'
               }]
              }
  
             concat: {
                build/app.js': ['build/vendors.js', 'build/app.js']
             }
  
             // ... other task configurations ...
  
          });

          grunt.registerTask('build', ['clean', 'bower', 'browserify', 'concat', 'copy']);

* Gulp on the other hand is all about streams and building complex pipelines with ease. Sample **gulpfile.js** 

        //import the necessary gulp plugins
        var gulp = require('gulp');
        var sass = require('gulp-sass');
        var minifyCss = require('gulp-minify-css');
        var rename = require('gulp-rename');

        //declare the task
        gulp.task('sass', function(done) {
          gulp.src('./scss/ionic.app.scss')
            .pipe(sass())
            .pipe(gulp.dest('./www/css/'))
            .pipe(minifyCss({
              keepSpecialComments: 0
          }))
          .pipe(rename({ extname: '.min.css' }))
          .pipe(gulp.dest('./www/css/'))
          .on('end', done);
        });
 
* In Grunt every file needs source and destination to be specified because dealing with IO , each task access files separately like opening the file , applying the changes and closing the file. These all doubles the effort and make very much slower compare to Gulp. Gulp uses _Node.js_ streams, and it executes faster as it does not have to operations like open/close file.

