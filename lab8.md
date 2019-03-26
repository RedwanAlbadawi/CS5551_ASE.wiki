# Objective

Understand the lab-8 source code and write an app to perform user authentication (email, password) using JWT token.

# Login

This page features two input boxes for email address and password.  Upon login, the JWT token is stored in local storage using a post request to the URL http://localhost:3000/api/login.  Once submitted, the app navigates to the home page:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab8/documentation/login_html.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab8/documentation/login_ts.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab8/documentation/login_page.png)

# Home

This page features a Show Details button.  When clicked, the token is pulled from local storage a get request is sent to URL http://localhost:3000/api/posts.  Then, the returned details (name, email) are populated on the page:

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab8/documentation/home_html.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab8/documentation/home_ts.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab8/documentation/home_page.png)

![](https://github.com/RedwanAlbadawi/CS5551_ASE/blob/master/lab8/documentation/home_page_details.png)

# Outcome

This was completely new to me and I will need to continue working with tokens to fully understand this workflow before implementing in our project.

