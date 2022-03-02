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
#c Contract Package