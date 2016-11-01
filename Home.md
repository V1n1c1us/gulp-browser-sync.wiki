![](https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcQ1GYyIxsTvls5GsTYG5JCqxb7VQuJzqupFqXrh6Gd8VGl8fobJMLp28ccd)

***
## Small Project Using Node.js + GULP with the plugin: Browser Sync

###Step 1:

>1. Install Node.js
      * Verify that the Node.js is active and 
      * Verify that the GULP is active
         * Version Node.js: node --version
         * Version GULP: gulp --version  
   
###Step 2:

>2. Boot the Project: 
      * npm init -y
      * It is created a file called package.js, was containing project information and its dependencies

### Step 3:
    
>3. Install Browser-Sync: 
      * npm install --save-dev gulp browser-sync

### Step 4:

>4. Create a file into project called "gulpfile.js"

* `var gulp = require('gulp'),`
*    `browserSync = require('browser-sync').create();`
* `gulp.task('default', () => {`
*     `browserSync.init({`
*            `server: './'`
*	`});`
*	`gulp.watch('./*.html').on('change', browserSync.reload);`
*    `});`

### Step 5:
>5. Execute:    
     * gulp







    

