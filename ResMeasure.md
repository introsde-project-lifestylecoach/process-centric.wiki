#### showByType (/measure/show/{id}/{type})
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


#### newMeasure(/measure/new)
> **HTTP REQUEST** : POST