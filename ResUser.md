## ResUser (/user)
   
#### newUser (/user/new )
> **HTTP REQUEST** : POST

Generate a new user and persist it into the DB. 
It is a POST request, that accept a JSON that describes the user. 
The JSON has the following format
   
```json
{
"uid":12345678,
"name":"John",
"surname":"Doe",
"sex":"M",
"birthdate":"1970/01/01",
"waist":"90",
"hip":"100"
} 
```
If the process is sucessfull, return the following JSON

```json
{
"success":"True"
}
```
otherwise return 
```json
{
"success":"False"
}
```

##### existUser ( /user/exist/{id})
> **HTTP REQUEST** : GET
   
It is a simple GET request that have for parameter the id of the user. It checks if the user exist into the DB, if yes return a JSON like the following:
```json
{
"success":"True"
}
```
Otherwise return
```json
{
"success":"False"
}
```

##### getProfile (/user/profile/{id}
> **HTTP REQUEST** : GET


#####  getBmi (/user/bmi/{id})
> **HTTP REQUEST** : GET
