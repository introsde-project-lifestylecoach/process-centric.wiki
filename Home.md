Welcome to the process-centric wiki!

## Resources

### ResUser (/user)
   
##### **POST REQUEST** newUser (/user/new )

Generate a new user. Is a POST request, that accept a JSON that describes the user. The JSON has the following format 
   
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

##### existUser ( /user/exist/{id}
    
##### getProfile (/user/profile/{id}
   
#####  getBmi (/user/bmi/{id})

### ResGoal (/goal)    
#####  deleteGoal (goal/delete/{uid}/{title})    
#####  newGoal (goal/new/{uid}/{oldTitle})"
#####  showgoals (goal/show/{id})

### ResMeasure (/measure)
#####  showByType (/measure/show/{id}/{type})
#####  newMeasure(/measure/new)
    