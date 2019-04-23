#### Get Users List 
```
Method          : GET
Endpoint        : http://localhost:5000/api/users?page=1
Content-Type    : application/json
Header          : x-auth-token:your_token
```
#### Response 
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

