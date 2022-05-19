# Authorization
## Authorization header:
'Authorization' -> Bearer + token
## Sign up
### Example request
url: localhost:3000/users
```json
{
    "email": "test1@test.pl",
    "password": "1234qwer",
    "first_name": "Test",
    "last_name": "Testowy",
    "birth_date": "2012-04-23",
    "phone": "111111111"
}
```
### Example response
```json
{
  "id": 2,
  "first_name": "Test",
  "last_name": "Testowy",
  "email": "test1@test.pl",
  "birth_date": "2012-04-23",
  "phone": "111111111",
  "role": 0,
  "created_at": "2022-05-16T20:36:19.482Z",
  "updated_at": "2022-05-16T20:36:19.482Z"
}
```
## Sign in
### Example request
url: localhost:3000/auth/login
```json
{
    "email": "test1@test.pl",
    "password": "1234qwer"
}
```
### Example response
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyLCJleHAiOjE2NTMzMzg3Nzd9.nRJlGxKftonJqVyo-zeGirtY8pZrtsLD8UImeTf9WPk"
}
```