### 1. Login 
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

**Response if true:**
```
{
    "message"   : "Login success",
    "token"     : "your-token"
}
```
**Response if false:**
```
{
    "error": {
        "message": "Email/Password not valid"
    }
}
```

### 2. Create New user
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

**Response:**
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

### 3. Get Users List 
```
Method          : GET
Endpoint        : http://localhost:5000/api/users?page=1
Content-Type    : application/json
Header          : x-auth-token:your_token
```
**Response**
```
{
    "page": 1,
    "totalPage" : 1,
    "perPage"   : 20,
    "dataCount" : 2,
    "totalData" : 2,
    "data": [
        {
            "_id"       : "5cbc7cff2f28f026732de54e",
            "firstName" : "Cristoph Adam",
            "lastName"  : "Sugianto",
            "email"     : "brtgz.id@gmail.com",
            "isAdmin"   : true,
            "isActive"  : true
        },
        {
            "_id"       : "5cbec3c3f59bbc492e98bdb8",
            "firstName" : "John",
            "lastName"  : "Doe",
            "email"     : "johndoe@gmail.com",
            "isAdmin"   : false,
            "isActive"  : true
        }
    ]
}
```

### 4. Get Users by ID 
```
Method          : GET
Endpoint        : http://localhost:5000/api/users/{id}
Content-Type    : application/json
Header          : x-auth-token:your_token
```
**Response**
```
{
    "isAdmin"       : false,
    "isActive"      : true,
    "_id"           : "5cbec3c3f59bbc492e98bdb8",
    "first_name"    : "John",
    "last_name"     : "Doe",
    "email"         : "johndoe@gmail.com"
}
```

### 5. Get Current User identified by Token
```
Method          : GET
Endpoint        : http://localhost:5000/api/users/me
Content-Type    : application/json
Header          : x-auth-token:your_token
```
**Response**
```
{
    "isAdmin"       : false,
    "isActive"      : true,
    "_id"           : "5cbec3c3f59bbc492e98bdb8",
    "first_name"    : "John",
    "last_name"     : "Doe",
    "email"         : "johndoe@gmail.com"
}
```

### 6. Edit User by ID
```
Method          : PUT
Endpoint        : http://localhost:5000/api/users/{id}
Content-Type    : application/json
Header          : x-auth-token:your_token
Request Body    : 
{
	"first_name"    :"John1",
	"last_name"     :"Doe2",
	"email"         : "johndoe-edit@gmail.com",
	"password"      : "123456",
	"isAdmin"       : true, //optional
	"isActive"      : false //optional
}
```
**Response**
```
{
    "isAdmin"       : true,
    "isActive"      : false,
    "_id"           : "5cbec3c3f59bbc492e98bdb8",
    "first_name"    : "John1",
    "last_name"     : "Doe2",
    "email"         : "johndoe-edit@gmail.com",
}
```

### 7. Delete User by ID
```
Method          : DELETE
Endpoint        : http://localhost:5000/api/users/{id}
Content-Type    : application/json
Header          : x-auth-token:your_token
```
**Response**
```
{
    "isAdmin"       : false,
    "isActive"      : true,
    "_id"           : "5cbec3c3f59bbc492e98bdb8",
    "first_name"    : "John1",
    "last_name"     : "Doe2",
    "email"         : "johndoe-edit@gmail.com",
}
```

