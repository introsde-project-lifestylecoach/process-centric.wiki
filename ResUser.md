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


##### existUser ( /user/exist/{id}
> **HTTP REQUEST** : GET
    
##### getProfile (/user/profile/{id}
> **HTTP REQUEST** : GET

#####  getBmi (/user/bmi/{id})
> **HTTP REQUEST** : GET
