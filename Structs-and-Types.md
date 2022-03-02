# Auth Package

### userRegister
Input required to register user used in HandleRegister()
```go
type userRegister struct {
	Name     string `json:"name"`
	Email    string `json:"email"`
	Username string `json:"username"`
	Password string `json:"password"`
}
```
***
#c Contract Package