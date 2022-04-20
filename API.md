# User Authentication
There are a couple of methods that are used for user authentication. One initialization function, InitAuth(), and three HTTP request handlers, HandleLogin(), HandleLogout(), and HandleRegister(). All of these methods can be found in the auth package in the auth.go file located in `/backend/src/_auth`. These functions handle user authentication along with the help of some third-party libraries. [Gorm](https://github.com/go-gorm/gorm) is used for the database management, [Gorilla/sessions](https://github.com/gorilla/sessions) is used for the session Management, and [Bcrypt](https://pkg.go.dev/golang.org/x/crypto/bcrypt) is used for the cryptography.

## InitAuth()
InitAuth() is used to initialize the database for storing the users. The function takes in two parameters, `sqliteFile string`, and `debugSQL bool`. The function does not return anything.
#### Parameters
`sqliteFile string`
* sqliteFile is the name of the database. If the database does not exist the function will create a new one.
`debugSQL bool`
* debugSQL opens a new database for debugging.

## HandleLogin()
HandleLogin() handles a login request. The function does not take any parameters but handles an HTTP POST request. The function does not return anything but sends either a success message or an error as an HTTP response. The request is expected to have a [userLogin](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#userlogin) JSON object as the body. After checking the request body, the function checks to see if the user is in the database with [Gorm](https://github.com/go-gorm/gorm). If the user is in the database the given password from the request body is hashed, with [Bcrypt](https://pkg.go.dev/golang.org/x/crypto/bcrypt), and compared to the stored hash in the database. If the hashes match the user is logged in and assigned a new session cookie with [Gorilla/sessions](https://github.com/gorilla/sessions).
#### Endpoint URL
`/api/login`
#### Request Body
[userLogin](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#userlogin) json object.
```
{
email: "email",
password: "password"
}
```
#### Response 
The response is an error message which results in a success or failure.
`"Login successful", http.statusOK`
Or
`"Password or username miss-match", http.StatusUnauthorized`

## HandleLogout()
HandleLogout() handles logging the user out. The function does not take any parameters and expects an HTTP GET request. The function does not return anything but sends an error message with either a `"Successful logout"` message or a `"No session found"` message. Upon logout, the session cookie is deleted.
#### Endpoint URL
'/api/logout'
#### Response
The response is an error message which results in a success or failure.
`"Successful logout", http.statusOK`
Or
`"No session found", http.StatusNotFound`

## HandleRegister()
HandleRegister() handles registering a new user. The function does not take any parameters and, expects an HTTP POST request. The request is expected to have a body that contains [userRegister](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#userregister) JSON object. The function does not return anything but sends an error message with either a `"Registration successful"` message or a `"Registration Failure"` message. The function hashes the given password with [Bcrypt](https://pkg.go.dev/golang.org/x/crypto/bcrypt) and stores an entry for the new user in the user_database database located in the `backend/data` directory, using [Gorm](https://github.com/go-gorm/gorm). The data is stored in the user table with the columns name, email, username, and hash. The format for this data can be seen in the [User](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#user) struct. The response is an error message either stating a failure or a success for registration.
#### Endpoint URL
`/api/create-account`
#### Request Body
[userRegister](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#userregister) json object.
```
{
name: "name",
email: "email",
username: "username",
password: "password"
}
```
#### Response
The response is an error message which results in a success or failure.
`"Registration successful", http.statusOK`
Or
`"Hash error or user conflict", http.StatusBadRequest`
***
## GetUserEmail()
HandleRegister() handles incorporated user sessions or cookies and keep track of all active users that are logged in to the website. The function does not take any parameters and, expects an HTTP GET request. The function excepted to receive a GET request. If there is a user active, it will return a successful HTTP status and otherwise it will throw an error, with an error message "No session found for user (user's email)". This helps us keep track of all the active user sessions in the backend. This was implemented using the gorilla sessions library in GOlang.
#### Endpoint URL
`/api/getuser`
#### Request Body
[userRegister](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#userregister) json object.
```
{
name: "name",
email: "email",
username: "username",
password: "password"
}
```
#### Response
The response is an error message which results in a success or failure.
`"Session found for user {user's email}", http.statusOK`
Or
`"No session found for user {user's email}", http.StatusForbidden` 


# Contracts
The contract package includes methods that handle getting, creating, deleting, searching, and editing contracts. All of these methods will be able to be found in the contract.go file located in the `/backend/src/_contract directory`. The storage of the contract databases is managed with [Gorm](https://github.com/go-gorm/gorm).

## InitContractDB()
InitContractDB() is used to initialize the database for storing the contracts. The function takes in two parameters, `sqliteFile string`, and `debugSQL bool`. The function does not return anything.
#### Parameters
`sqliteFile string`
* sqliteFile is the name of the database. If the database does not exist the function will create a new one.
`debugSQL bool`
* debugSQL opens a new database for debugging.

## HandleGetContract()
HandleGetContract() handles HTTP GET requests for contracts. The function does not accept any parameters but expects query parameters in the URL. The function will send a response with a [Contract](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#contract) JSON object which is a condensed contract containing important information that may be used for indexing and searching. If no contract exists then an error is sent stating that no contracts exist for the given search. the contracts are selected from the contracts_database.db database located in the `/backend/data` directory. If s "*" is supplied for the `contractID` then the function will respond with a `ContractList` JSON object containing all of the contracts owned by the specified attorney.
#### Endpoint URL
`/api/get-contract`
#### Query Parameters
Currently the function queries for a specific contract, `contractID`, owned by a specific attorney, `AttorneyEmail`.
`/api/get-contract?attorneyID=<attorney email>&cotractID=<contract ID>`
#### Response Body
The response will be in the form of a [Contract](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#contract) JSON object, or in the form of a [ContractList](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#contractlist) JSON object.
```
{
ContractID: "contract_ID",
ContractType: "contract_type",
DateCreated: "date_created",
TerminationDate: "termination_date",
ValidSigniture: "valid_signiture",
PaymentType: "payment_type",
AmountPaid: "amount_paid",
AmountOwed: "amount_owed",
AttorneyName: "attorney_name",
AttorneyID: "attorney_ID",
ClientName: "client_name",
ClientID: "client_ID"
}
```

## HandleFileUpload()   
HandleFileUpload() handles uploading a pdf file of the contract to the backend database. The function does not accept any parameters but does expect multipart form data and URL query parameters to initialize the entry for the uploaded contract. The uploaded file is stored in the `/backend/data/contract_store`. Along with storing the contract in the contract_store as a [Contract](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#contract) JSON object, an entry is made in the contracts_database.db database. The entry contains the filename of the contract so it can be located via a [Gorm](https://github.com/go-gorm/gorm) query. This avoids storing the pdf file in the [Gorm](https://github.com/go-gorm/gorm) database. If the URL queries or the file type is invalid an error is thrown. Upon a successful upload, the function responds with an HTTP StatusOK.
#### Endpoint URL
`/api/upload`
#### Query Parameters
The function currently takes in multiple parameters to initialize important information about the uploaded contract. Ihe required fields are `contract_type` as a string, `termination_date` as a string, `payment_type` as a string, `ammount_paid` as a float64, `ammount_owed` as a float64, `client_email` as a string, and `client_name` as a string.   
`/api/upload?contract_type=<contract type>&termination_date=<termination date>&payment_type=<payment type>&ammount_paid=<ammount paid>&ammount_owed=<ammount owed>&client_email=<client email>&client_name=<client name>`
#### Response
http status response, ok or error.

## HandleFileDownload()
HandleFileDownload() handles getting a contract from the database. The function does not accept any parameters but does expect two URL query parameters to search the database for the desired contract. The `contracts_database.db` database is queried with the URL parameters to get the file location of the contract. The query will throw an error if the contract doesn't exist. The response of the request will contain the contract.
#### Endpoint URL
`/api/download`
#### Query Parameters
The function takes in two URL query parameters. The first is the 'attorney_email' as a string and the second is the `contract_id` as an eight digit hex string.   
`/api/download?attorney_email=<attorney email>&contract_id=<contract id>`
#### Response
The PDF file of the desired contract, or an http StatusNotFound error.
## HandleCountContracts()
HandleCountContracts() counts the number of contracts an attorney currently has. The function takes no parameters, but expects a URL query containing the attorney email of the desired attorney. The function responds with an integer detailing how many contracts that attorney has.
#### Endpoint URL
`/api/count-contracts`
#### Query Parameters
The function takes one URL query parameter, the `attorney_email`.
`/api/count-contracts?attorney_email=<attorney_email>`
#### Response 
The response is an integer detailing how many Contracts the queried attorney has.   
# Messages
The messages package includes methods that handle sending and receiving messages between users on the application. All of the methods and functionality can be found in the messages.go file located in the `/backend/src/_messages' directory. The storage of messages are handled by [Gorm](https://github.com/go-gorm/gorm).

## InitMessageDB()
InitMessageDB() is used to initialize the database for storing messages. The function takes in two parameters, `sqliteFile string`, and `debugSQL bool`. The function does not return anything.
#### Parameters
`sqliteFile string`
* sqliteFile is the name of the database. If the database does not exist the function will create a new one.
`debugSQL bool`
* debugSQL opens a new database for debugging.
## HandleGetMessage()
HandleGetMessage() handles getting messages from the backend database. The function does not take any parameters, but it does expect three URL parameters: sender, receiver, and n. n is the number of messages to get from the database. the sender is who sent the message and the receiver is who received the message. The function will throw an error if the messages can't be found. The function responds with either [MessageList](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#messagelist) JSON object containing all of the requested messages or a `http.StatusNotFound` error. There is the option to pass a "\*" as either the sender or the receiver to act as a wildcard. If a "\*" is provided as the receiver the function will return n messages for the specified sender no matter the receiver of the message. The same applies to the sender if the "\*" is passed to the receiver.
#### Endpoint URL
`/api/get-message`
#### Query Parameters
The function takes Three URL Query Parameters. The first parameter is the `sender` as a string. The second parameter is the `receiver` of the messages. Finally, the last parameter is `n` as an integer of the amount of messages to retrieve.
`/api/get-message?sender=<sender>&receiver=<receiver>&n=<number_of_messages>`
#### Response
The response of the function is a list of messages in a JSON encoding.
## HandleSendMessage()
HandleSendMessage() handles sending a message to the database. The function does not take any parameters, but it does expect an HTTP POST request. The body of the post should be a [Message](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#message) struct and contain form data with the sender, receiver, message body, and the time of the message. The time is an integer and should be in UNIX time. If the form is not in the correct format the function will respond with a `http.StatusBadRequest` error. Otherwise, the function will respond with a `http.StatusOK` response and save the message to the `message_database.bd` database.
#### Endpoint URL
`/api/send-message`
#### Request body
Message JSON object.
```
{
	sender:      "sender",
	receiver:    "receiver",
	message:     "message",
	time:        "time"
}
```
#### Response
The response is either `http.StatusOK` on success or `http.StatusBadRequest` on an error.

## HandleCountMessages()
HandleCountMessages() counts the number of messages received by a particular attorney. The function takes no parameters but expects a URL query containing the attorney email of the desired attorney. The function responds with an integer detailing how many messages the attorney has received.
#### Endpoint URL
`/api/count-messages`
#### Query Parameters
The function takes one URL query parameter, the `attorney_email`.
`/api/count-messages?attorney_email=<attorney_email>`
#### Response 
The response is an integer detailing how many messages the queried attorney has received.
