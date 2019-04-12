# Objective

Create a register and user details page using PUG template engine.  When a user registers store their cookie and retrieve their information on click of profile button.  Use express.static() to load CCS files for page formatting.

# Home Page

The home page contains a register form where the user can input their email and password.  On click of 'register', their cookie is stored in express (res.cookie('cookie', req.body).render('home');).  The home page is rendered back to the user at this point:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/login-user.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/login-user-console.png)

Then, the user can click the 'profile' button which gets the cookie stored in express and renders the user.pug view to display their details:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/user-details-cookie.png)

The cookie that is passed can be seen in the console:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/user-details-console.png)

Below shows another test of this application for a new user:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/second-test-login.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/second-test-details.png)

This application contains the home.pug and user.pug views:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/home_pug.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/user.pug.png)

styles.css and bootstrap.min.css are the stylesheets referenced in the pug files which are located in the public folder.  The public folder is used by express as well (app.use(express.static('public'));).  The background image is also loaded from the public folder:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab9/Documentation/css.png)
