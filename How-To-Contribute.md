### Introduction

There's a red thin line in what can be modified as part of being an open source project and the right of the original creaor on the theme. We've identified three possible scenarios:

a) **minor modification**: this is a modification to an existing theme, potentially a bugfix or something that would increase the compatibility without substantial layout change. In this case create a pull request against the original theme.

b) **modded theme**: You clone an existing theme and create your own version. Feel free to do so and change as much as you want but do change the revision adding a suffix to the theme name. so e.g. rs232 becomes rs232_v2. You get the picture.

c) **new theme**: green field, just send a pull request end you're done

Please follow the, TTB naming convention: https://tomatothemebase.eu/?page_id=47

### How to act

We will work off the forking model: https://guides.github.com/activities/forking/

### Step 1: Fork it

* Fork base repo (https://github.com/Fresh-Tomato/tomato-theme-base) to your user space (eg. github.com/<username\>/tomato-theme-base)
* Clone repo from your user space to your local space (ie. computer)
* This step only needs to be done once

### Step 2: Change It

* Make changes to your theme
* Commit changes in your local space
* Push changes to your user space

### Step 3: Pull It

* Create a Pull Request (PR) from your user space (github.com/<username\>/tomato-theme-base/pulls)
* Select your branch (default: `main`) on the right hand side
* Target the upstream repo (Fresh-Tomato/tomato-theme-base) on the left hand side
* Select `update/theme` from drop-down as the destination branch you would like to merge into
* Continue by clicking "Create Pull Request"

### Step 4: Merge It

* The admins will get a notification
* After it has been reviewed, it will be merged in
* The merge process will kick off a process that will zip up all the themes and push it to a web server
* Yes, you no longer have to zip the themes up yourself anymore! :)
* From here, the zip files will be manually uploaded to https://tomatothemebase.eu

### Step 5: Use It

* Point your router's theme URL to: https://tomatothemebase.eu/wp-content/uploads (as per usual)
* Choose your new/updated theme
* Voila!