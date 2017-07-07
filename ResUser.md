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

##### existUser (/user/exist/{id})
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

It is a GET request that take in input the id of the user, and return his actual profile. The profile is in JSON format and contains the following fields:

```json
{
"name":"John",
"surname":"Doe",
"height":"180",
"birthdate":"1970/01/01",
"weight":"80",
"waist":"90",
"hip":"100"
}
```
if there some problem during the request, it return an empty JSON.

#####  getBmi (/user/bmi/{id})
> **HTTP REQUEST** : GET

This is a GET request that take as parameter the id of a given user. It returns a JSON who describes the the BMI and other statistics about the user. For doing this we use an external API, all the info about it are visible [HERE](https://market.mashape.com/navii/bmi-calculator)