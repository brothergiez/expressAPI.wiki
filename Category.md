### Add Category
```
Method          : POST
Endpoint        : http://localhost:5000/api/categories
Content-Type    : application/json
Header          : x-auth-token:your_token
Request Body    : 
{
	"name":"Entertainment"
}
```
**Response**
```
{
    "_id"   : "5cbece1ff59bbc492e98bdb9",
    "name"  : "entertainment"
}
```

### Get Categories
```
Method          : GET
Endpoint        : http://localhost:5000/api/categories?page=1
```
**Response**
```
{
    "page": "1",
    "totalPage": 1,
    "perPage": 5,
    "dataCount": 3,
    "totalData": 3,
    "data": [
        {
            "_id"   : "5cbece1ff59bbc492e98bdb9",
            "name"  : "entertainment"
        },
        {
            "_id"   : "5cbc7d36ec4911267963addf",
            "name"  : "movie"
        },
        {
            "_id"   : "5cbe0c22723a6e3e7078a7db",
            "name"  : "news"
        }
    ]
}
```

### Edit Category by ID
```
Method          : PUT
Endpoint        : http://localhost:5000/api/categories/{id}
Content-Type    : application/json
Header          : x-auth-token:your_token
Request Body    : 
{
	"name":"Sport"
}
```
**Response**
```
{
    "_id"   : "5cbece1ff59bbc492e98bdb9",
    "name"  : "sport"
}
```

### Delete Category by ID
```
Method          : DELETE
Endpoint        : http://localhost:5000/api/categories/{id}
Content-Type    : application/json
Header          : x-auth-token:your_token
```
**Response**
```
{
    "_id"   : "5cbece1ff59bbc492e98bdb9",
    "name"  : "sport"
}
```

