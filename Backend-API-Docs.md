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