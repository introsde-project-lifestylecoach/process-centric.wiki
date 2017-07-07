##### showByType (/measure/show/{id}/{type})
> **HTTP REQUEST** : GET

It is a GET request with two parameters, the user id and the type. It shows all the measure of a given type of the user which the parameter id. The result is a JSON containing different measures like the following: 

```json
[
{
"uid":"12345678",
"measureType":"weight",
"measureValue":"80",
"date":"2017/01/01"
}
{
"uid":"12345678",
"measureType":"weight",
"measureValue":"81",
"date":"2017/01/02"
}
]
```
If something wrong happen, the call return a bad HTTP status.

***
##### newMeasure(/measure/new)
> **HTTP REQUEST** : POST

This is a POST request. It adds a measure of a type defined in an input JSON like the following one:

```json
{
"uid":12345678,
"measureType":"weight",
"measureValue":"80",
"date":""
}
```
If something go wrong it returns a bad HTTP status.

**WARNING**: date can be empty, because we overwrite it with the date of the server.