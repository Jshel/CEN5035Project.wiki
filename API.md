# User Authentication
There are a couple of methods that are used for user authentication. One initialization function, InitAuth(), and three http request handlers, HandleLogin(), HandleLogout(), and HandleRegister(). All of these methods can be found in the auth package in the auth.go file located in /backend/src/_auth. These functions handle user authentication along with the help of some third party libraries. Gorm is used for the database management, Gorilla is used for the session Management, and Bycrypt is used for the cryptography.

## InitAuth()
InitAuth() is used to initialize the database for storing the users. The function takes in two parameters, `sqliteFile string`, and `debugSQL bool`. The function does not return anything.
#### Parameters
`sqliteFile string`
* sqliteFile is the name of the database. If the database does not exist the function will create a new one.
`debugSQL bool`
* debugSQL opens a new database for debugging.

## HandleLogin()
HandleLogin() handles a login request. The function does not take any parameters but handles a HTTP POST request. The function des not return anything, but sends either a success message or an error as a http response. The request is expected to have a `userLogin` json object as the body. After checking the request body, the function checks to see if the user is in the database with Gorm. If the user is in the database the given password from the request body is hashed, with Bycrypt, and compared to the stored hash in the database. If the hashes match the user is logged in and assigned a new session cookie with Gorilla/sessions.
#### Endpoint URL
`/api/login`
#### Request Body
`userLogin` json object.
```
{
email: "email",
password: "password"
}
```
#### Response Body
`Status` json object.
```
{
status: "status"
message: "message"
}
```



