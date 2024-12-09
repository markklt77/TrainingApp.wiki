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
  id: 1,
  sets: 2,
  reps: 8,
  weight: 300,
  exerciseType: ''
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

{ 'message': 'success' }

```

### Exercises

* GET api/exercises/types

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
 'message': 'successfully deleted'
}

```

DELETE api/exercises/types/:exerciseTypeId


```js 

{
 'message': 'successfully deleted'
}

```



