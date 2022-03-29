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