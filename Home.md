Welcome to the UserProfileAPI wiki!

In this project, we have built an API for authenticating the user, displaying the profile information and updating them. For building the API, we have used Node JS. Mongo Database serves as the database for our application. The database is connected from the Node JS using Mongoose.

The API is deployed in the Amazon EC2. The public URL for the API is **ec2-3-89-187-121.compute-1.amazonaws.com**. The database runs in the port **3000**. So the final URL will be **_ec2-3-89-187-121.compute-1.amazonaws.com:3000_**

The API routes are:
Signup : **ec2-3-89-187-121.compute-1.amazonaws.com:3000/signup** ; HTTP Method: POST
The body should include email, password, first_name, last_name.

Sign in : **ec2-3-89-187-121.compute-1.amazonaws.com:3000/signin** ; HTTP Method: POST
The body should include email and password.

Fetch User Detail : **ec2-3-89-187-121.compute-1.amazonaws.com:3000/userprofile** ; HTTP Method: GET
The email of the user should be fed in the query params and the token of the user should be provided in the Authorization with the type specified as _Bearer Token_

Edit User Detail : **ec2-3-89-187-121.compute-1.amazonaws.com:3000/userprofile** ; HTTP Method: PUT
The body should include the user details in the JSON format with the token specified in the authorization.

The API has been consumed in the Mobile Application using Okhttp.