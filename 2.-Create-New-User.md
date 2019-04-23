#### Create New user
```
Method          : POST
Endpoint        : http://localhost:5000/api/users
Content-Type    : application/json
Header          : x-auth-token:your_token
Request Body    :
{
	"first_name":"John",
	"last_name":"Doe",
	"email": "johndoe@gmail.com",
	"password": "password"
}
```

#### Response:
```
{
    "_id"           : "5cbec3c3f59bbc492e98bdb8",
    "first_name"    : "John",
    "last_name"     : "Doe",
    "email"         : "johndoe@gmail.com",
    "isAdmin"       : false,
    "isActive"      : true
}
```
