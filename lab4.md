# Objective

Create an Ionic mobile app which includes a login, register, and home page.  The home page should include two rest service api's.  Also, included 3 unit tests for the project.

# Features/Steps

The app features a login page which creates an alert for successful and unsuccessful logins:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/login_page_1.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/login_page_2.png)

Currently, the only validation is on admin as we will be including a database connection as part of lab5:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/login_ts.png)

The registration page also includes alerts for successful and unsuccessful registration:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/register_page_1.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/register_page_2.png)

Again, minimal validation is performed, only a check on the fields to ensure they are not null and also that the two password fields match:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/register_ts.png)

Lastly, the home page includes api calls to Google Knowledge Graph Search and Google Places.  Currently only Google Knowledge Graph Search is working:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/home_page_1.png)

I emailed with Sirisha and Bhargavi and also attended office hours but we were unable to fix the CORB issue:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/home_page_2.png)

Also, the app includes unit tests for all components.  Here is the unit test for the Register page:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/component_ts.png)

Lastly, the unit test output:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab4/WikiPics/Jasmine_Unit_Tests.png)

# Limitations

There are limitations on the login and register page as we will be including a connection to the Firebase database as part of lab5.  Also, as stated above, I was unable to determine a fix for the CORB issue.

# References

Tutorial-4 source code (from class) <br>
https://www.w3schools.com/ <br>
https://www.youtube.com/watch?v=0jamhGf-8ww&list=PLYxzS__5yYQljbuGjaeugpqs9U07gS5P5&index=1