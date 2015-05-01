## Create a User
`curl -i -H "Accept: application/json" -X POST -d "email=foo&password=bar" http://localhost:7667/api/v1/users` results in:

```
HTTP/1.1 201 Created
X-Powered-By: Express
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Origin, X-Requested-With, Content-Type, Accept
Content-Type: application/json; charset=utf-8
Content-Length: 62
ETag: W/"3e-4fc6699c"
Date: Fri, 01 May 2015 09:02:09 GMT
Connection: keep-alive

{"message":"registered user","_id":"5543410f7dc0ad507f6574cf"}~  
```

## Get Token
`curl -i -X POST -H "Content-Type: application/json" -d '{"email":"foo", "password": "bar"}' http://localhost:7667/api/v1/users/5543410f7dc0ad507f6574cf/authenticate` results in: 
```
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Origin, X-Requested-With, Content-Type, Accept
Content-Type: application/json; charset=utf-8
Content-Length: 113
ETag: W/"71-5bcd97f8"
Date: Fri, 01 May 2015 09:03:31 GMT
Connection: keep-alive

{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6ImZvbyJ9.R8yXEp8NHQIDvM1ayoBIuc88go0mQx2UmGkJB7fEcYg"}~         
```