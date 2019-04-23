#### Login 
```
Method          : POST
Endpoint        : http://localhost:5000/api/auth
Content-Type    : application/json
Request Body    :
{
	"email":"brtgz.id@gmail.com",
	"password":"1234567"
}
```

#### Response if true:
```
{
    "message"   : "Login success",
    "token"     : "your-token"
}
```
#### Response if false: 
```
{
    "error": {
        "message": "Email/Password not valid"
    }
}
```