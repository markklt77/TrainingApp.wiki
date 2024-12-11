### Workouts
* GET api/workouts

```js 
{

 workouts: [
  {
   id: 1,
   user: '',
   focus: arms
  }
 ]

}
```

* GET api/workouts/:workoutId
```js 
{

 id: 1,
 user: '',
 focus: arms
 exercises: [
 {
  id: 1,
  sets: 2,
  reps: 8,
  weight: 300,
  exerciseType: ''
 }
 ]

}
```

* POST api/workouts

```js
{
 id: 2,
 user: 'demo',
 focus: 'legs'
}
```

* PUT/PATCH api/workouts/:workoutId

```js
{
 
 id: 2,
 user: 'demo',
 focus: 'chest'

}
```

* DELETE api/workouts/:workoutId

```js 

{ message: 'successfully deleted' }

```

### Exercises

* GET api/exercises/types

```js 

{
 exerciseTypes: [
  id: 1,
  name: 'lat pulldowns'
 ]
}

```

* GET api/exercises/types/:exerciseTypeId

```js 

{
  id: 1,
  name: 'lat pulldowns'
}

```

GET api/exercises

```js 

{
 exercises: [
   id: 1,
   sets: 2,
   reps: 8,
   weight: 300,
   exerciseType: 'Dumbell curls',
   workoutId: 1
 ]
}

```

GET api/exercises/:exerciseId

```js 

{
 id: 1,
 sets: 2,
 reps: 8,
 weight: 300,
 exerciseType: 'Dumbell curls',
 workoutId: 1
}

```

POST api/exercises/types

```js

{
 id: 2,
 name: 'leg press'
}


```

POST api/exercises

```js 

{
 id: 1,
 sets: 2,
 reps: 8,
 weight: 300,
 exerciseType: 'Dumbell curls',
 workoutId: 1
}

```

PUT/PATCH api/exercises

```js 

{
 id: 1,
 sets: 2,
 reps: 8,
 weight: 275,
 exerciseType: 'Barbell Bench',
 workoutId: 1
}

```

DELETE api/exercises/:exerciseId


```js 

{
 message: 'successfully deleted'
}

```

DELETE api/exercises/types/:exerciseTypeId


```js 

{
 message: 'successfully deleted'
}

```


### Foods

GET api/foodtypes

```js

{
 foodtypes: [
  id: 1,
  name: egg
 ]
}

```

GET api/foodtypes/:foodTypeId

```js

{
  id: 1,
  name: egg
}

```

GET api/amounts

```js

{
 amounts: [
  id: 1,
  foodType: 'egg',
  user: 'demo',
  quantity: '6 eggs',
  calories: 360
 ]
}

```

GET api/amounts/:amountId

```js

{
  id: 1,
  foodType: 'egg',
  user: 'demo',
  quantity: '6 eggs',
  calories: 360
}

```

POST api/amounts

```js

{
  id: 1,
  foodType: 'egg',
  user: 'demo',
  quantity: '6 eggs',
  calories: 360
}

```

POST api/foodtypes

```js

{
  id: 1,
  name: egg
}

```

PUT/PATCH api/amounts/:amountId

```js

{
  id: 1,
  foodType: 'rice',
  user: 'demo',
  quantity: '2 cups',
  calories: 360
}


DELETE api/amounts/:amountId

```js 

{
message: 'successfully deleted'
}

```

DELETE api/foodtypes/:foodTypeId

```js 

{
message: 'successfully deleted'
}

```

### Weights

GET api/weights
```js
{
  weights: [
   {
     id: 1,
     weight: 200,
     user: 'demo'
   }
  ]
}
```
GET api/weights/:weightId
```js
 {
    id: 1,
    weight: 200,
    user: 'demo'
 }
```

POST api/weights
```js
{
   id: 1,
   weight: 200,
   user: 'demo'
}
```

DELETE api/weights/:weightId

```js
{
 message: 'successfully deleted'
}
```




