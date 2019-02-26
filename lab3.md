# Objective

Create a Nutritionix app which includes login and register pages.  When a user registers, the credentials are to be stored in the local storage.  The Nutitionix page should display calories, serving weight in grams, and perform text to speech.

# Features

Routing was implemented for this app so that navigation between components was supported:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab3/Pics/routing.png)

This app also features an auth service which allows user to be authenticated for the Nutritionix page.  Also, a guard has been implemented to block access to this page unless the user is authenticated:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab3/Pics/auth_service.png)

# Steps

The app features three components, login, register, and Nutritionix.

The register page allows users to register for the service by inputting their username, password, and confirm their password.  The component checks that both password fields match before registering the user:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab3/Pics/register_html.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab3/Pics/register_typescript.png)

The login page accepts the username and password and checks local storage to determine if the credentials match what is stored in local storage:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab3/Pics/login_html.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab3/Pics/login_typescript.png)

If so, the home button is then activated and the user can navigate to the Home/Nutritionix page.  The Nutritionix page allows user to input a food and then displays calories and serving weight in grams.

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab3/Pics/nutritionix_html.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab3/Pics/nutritionix_typescript.png)

# Limitations

We we're unable to implement the Watson Text-To-Speech service.  Also, buttons are not dithered when inactivated which is not ideal.

# References

tutorial-II source code (from class) <br>
https://www.youtube.com/watch?v=3ZkGUI6KNHY <br>
https://www.w3schools.com/