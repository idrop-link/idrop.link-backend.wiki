## Create a User
```
curl -i -X POST -d "email=foo&password=bar" http://localhost:7667/api/v1/users
``` results in:

```
{"message":"registered user","_id":"5543410f7dc0ad507f6574cf"}~  
```

## Get Token
```
curl -i -X POST -d '{"email":"foo", "password": "bar"}' http://localhost:7667/api/v1/users/5543410f7dc0ad507f6574cf/authenticate
``` results in:

```
{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6ImZvbyJ9.R8yXEp8NHQIDvM1ayoBIuc88go0mQx2UmGkJB7fEcYg"}~         
```

## Get the User
```
curl -i -X GET -H "Authorization: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6ImZvbyJ9.R8yXEp8NHQIDvM1ayoBIuc88go0mQx2UmGkJB7fEcYg" http://localhost:7667/api/v1/users/5543410f7dc0ad507f6574cf
``` results in: 
```
{"_id":"5543410f7dc0ad507f6574cf","email":"foo","creation_date":"2015-05-01T09:02:07.849Z"}~
```