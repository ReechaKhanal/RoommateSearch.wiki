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
    "Place_id" : int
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
    "expires" : expirationTime,
    "httpOnly" : true,
    "secure" : true,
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
    "place_id" : int,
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
    "expires" : expirationTime,
    "httpOnly" : true,
    "secure" : true,
}
```
