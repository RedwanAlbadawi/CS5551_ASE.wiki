# Objective

Deploy our lab9 application using Heroku.

## Step 1

Signup with Heroku and create a new app:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/create_app.png)

## Step 2

Download Heroku CLI and login through the CLI:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/heroku_login.png)

## Step 3

Add Procfile to existing project:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/add_Procfile.png)

## Step 4

Determine the current version of node and npm installed locally:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/node_npm_v.png)

## Step 5

Update package.json file with details from step 4:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/package_json_update.png)

## Step 6

Update index.js file to scan for a port instead of being hardcoded to port 3000:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/index_js_port_scan.png)

## Step 7

Initialize git repo in project folder:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/git_add_.png)

## Step 8

Commit project to newly created git repo:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/git_commit.png)

## Step 9

Push commit to heroku master:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/git_push_heroku_master.png)

## Step 10

Determine project's Heroku URL:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/heroku_url.png)

## Step 11 

Navigate to URL and test application:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/heroku_app_home.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab10/documentation/heroku_app_details.png)

# HEROKU URL

https://bmr-lab10.herokuapp.com/

# Outcome

Deploying my project to Heroku was very straight forward and simple.  I followed the steps above and only had 1 issue.  I initially named the procfile with a lowercase p.  Using '_heroku logs --tail_' gave me an error stating this should be renamed with an uppercase P (Procfile).  Once I updated this and pushed the changes to the master my application was working as expected.