# Auth Package
### userRegister
Struct used to manage data to register a user in [HandleRegister()](https://github.com/Jshel/CEN5035Project/wiki/API#handleregister).
```go
type userRegister struct {
	Name     string `json:"name"`
	Email    string `json:"email"`
	Username string `json:"username"`
	Password string `json:"password"`
}
```
### userLogin
Struct used to login a user in [HandleLogin()](https://github.com/Jshel/CEN5035Project/wiki/API#handlelogin).
```go
type userLogin struct {
	Email    string `json:"email"`
	Password string `json:"password"`
}
```
### User
Struct used to manage a user in [HandleRegister()](https://github.com/Jshel/CEN5035Project/wiki/API#handleregister) and [HandleLogin()](https://github.com/Jshel/CEN5035Project/wiki/API#handlelogin).
```go
type User struct {
	Name     string `json:"name"`
	Email    string `json:"email"`
	Username string `json:"username"`
	Hash     []byte `json:"hash"`
}
```
***
# Contract Package

### Contract
Struct used to manage indexable contract information. used in [HandleGetContract()](https://github.com/Jshel/CEN5035Project/wiki/API#handlegetcontract). New entries are created with [HandleFileUpload()](https://github.com/Jshel/CEN5035Project/wiki/API#handlefileupload). The contract itself is stored in `/backend/data/contract_store`, although the `ContractName` field contains the path to the contract for future lookup. This avoids storing the PDF file as a BLOB in the database.
```go
type Contract struct {
	ContractID   string `json:"contract_ID"`
	ContractType string `json:"contract_type"`
	ContractName string `json:"contract_path"`

	DateCreated     string `json:"date_created"`
	TerminationDate string `json:"termination_date"`

	ValidSigniture bool `json:"valid_signiture"`

	PaymentType string  `json:"payment_type"`
	AmountPaid  float64 `json:"amount_paid"`
	AmountOwed  float64 `json:"amount_owed"`

	AttorneyName  string `json:"attorney_name"`
	AttorneyEmail string `json:"attorney_email"`

	ClientName  string `json:"client_name"`
	ClientEmail string `json:"client_email"`
}
```
### ContractList
Struct used to manage a list of contracts. Used in [HandleGetContract()](https://github.com/Jshel/CEN5035Project/wiki/API#handlegetcontract) to return a list of contracts
```go
type ContractList struct {
	Contracts []Contract
}
```
# Message package


### Message
Struct used to manage messages. Used in [HandleGetMessage()](https://github.com/Jshel/CEN5035Project/wiki/API#handlegetmessage) when a message or messages are retrieved from the database. The struct is also used in [HandleSendMessage()](https://github.com/Jshel/CEN5035Project/wiki/API#handlesendmessage) to create a message when a user sends a message to another. the struct has four different attributes. The `Sender` is the sender of the message. The `Receiver` is the receiver of the message. The `Message` is the body of the message. Finally, the `Time` is the UNIX time of when the message was created.

```go
type Message struct{
	Sender	string `json:"sender"`
	Receiver	string `json:"receiver"`
	Message	string `json:"message"`
	Time 	int64 `json:"time"`
}
```
### MessageList
MessageList is a struct that contains a list of [Messages](https://github.com/Jshel/CEN5035Project/wiki/Structs-and-Types#message). This struct is used in [HandleGetMessage()](https://github.com/Jshel/CEN5035Project/wiki/API#handlegetmessage) to return a list of messages.
```go
type MessageList struct {
	Messages []Message
}
```