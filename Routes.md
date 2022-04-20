# GET all user data
Sends all non-confidential user data from the database 
```
GET /getAllUserInfo
```
Response:
```
{
    "id" : int,
    "name" : string,
    "gender" : string,
    "age" : int,
    "occupation" : string,
    "image" : string,
    "phNumer" : string,
    "hasPlace" : bool
}
```
# POST user login
Verifies user's login and returns a cookie
```
POST /login
```
Request:
```
{
    "email" : string,
    "password" : string
}
```
Responses:

If an nonexistent email is submitted
```
400 Invalid email
```

If the password does not match
```
400 Invalid Login
```
If valid login, a cookie is sent
```
{
    "name" : "token",
    "value" : JWTToken,
    "expires" : expirationTime
}
```
# POST user sign up
Allows the creation of a new user and adds them to the database
```
POST /sign_Up
```
Request:
```
{
    "id" : int,
    "name" : string,
    "gender" : string,
    "age" : int,
    "occupation" : string,
    "image" : string,
    "phNumer" : string,
    "hasPlace" : bool
    "login_var" : {
        "email" : string,
        "password" : string   
    }
}
```
Responses:

If provided email already exists in the database:
```
400 Invalid email
```
If an invalid entry is given
```
400 Invalid entry
```
If valid sign up, a cookie is sent
```
{
    "name" : "token",
    "value" : JWTToken,
    "expires" : expirationTime
}
```
# GET logged in user
Retrieves the currently logged in user's info
```
GET /getLoggedInUser
```
Response:

If the user has a valid cookie:
```
HTTP: 200
{
    "id" : int,
    "name" : string,
    "gender" : string,
    "age" : int,
    "occupation" : string,
    "image" : string,
    "phNumer" : string,
    "hasPlace" : bool
    "login_var" : {
        "email" : string, 
    }
}
```
If the user has an invalid cookie:
```
400 Invalid login token
```
# GET filtered data by distance
filter's users based on x distance from a given location
```
GET /getFilterDistance
```
URL parameters:
```
latitude,
longitude,
distance
```
Responses:
If a certain URL parameter could not parsed
```
400 could not parse x
```
If successful, an array of user's are sent
```
200
{
    "id" : int,
    "name" : string,
    "gender" : string,
    "age" : int,
    "occupation" : string,
    "image" : string,
    "phNumer" : string,
    "hasPlace" : bool
}[]
``` 
# WS /ws
Creates a web-socket for chat communication