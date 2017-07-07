***
##### newGoal (/goal/new/{uid}/{oldTitle})
> **HTTP REQUEST** : POST

This is a POST request that takes in input two parameters that are the user id and the old title (must be empty if we want to create a new goal). In addition it takes in input a JSON who describes the the goal that we want to insert. In particular this input JSON must be like the following one : 

```json
{
"title":"Lose weight",
"description":"Go to walk",
"status":"True",
"condition":"step < 1000"
}
```
**WARNING**: the field condition must be mandatorily composed by 3 field that are:
1. our measure type eg. step, weight, height, ecc.
2. '<' or '>'
3. numeric quantity that is our objective

If something go wrong during the request, it returns a bad HTTP status.

***
##### deleteGoal (/goal/delete/{uid}/{title})
> **HTTP REQUEST** : GET

It is a simple GET request that have for parameter the id of the user and the title of the goal that we want to delete. If the call has success, it return a JSON like the following:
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

***
##### showgoals (/goal/show/{id})
> **HTTP REQUEST** : GET

It is a GET request whith one parameter that is the id of the user. This call return all the goals that the user has setted. In particular it returns a JSON containing all the goals in the following format: 

```json
[
{
"title":"Live healty",
"description":"Go to walk",
"status":"True",
"condition":"step < 1000"
}
{
"title":"Lose weight",
"description":"Don't be fat!",
"status":"True",
"condition":"weight < 70"
}
]
```
