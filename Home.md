## Small Project Using Node.js + GULP with the plugin: Browser Sync

###Step 1:

>Install Node.js
>OBS: 1 - Verify that the Node.js is active and Verify that the GULP is active
             Version Node.js: node --version
             Version GULP: gulp --version  
   
###Step 2:

>Boot the Project: npm init -y
>It is created a file called package.js, was containing project information and its dependencies

### Step 3:
    
>Install Browser-Sync: npm install --save-dev gulp browser-sync

### Step 4:

>Create a file into project called "gulpfile.js"

*`var gulp = require('gulp'), `
*    `browserSync = require('browser-sync').create();`
	
*`gulp.task('default', () => {`
*     `browserSync.init({`
*            `server: './'`
*	`});`
*	`gulp.watch('./*.html').on('change', browserSync.reload);`
*    `});`




    

