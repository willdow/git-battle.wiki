# Apply vs. Call vs. Bind Examples
• Call invokes the function and allows you to pass in arguments one by one.

• Apply invokes the function and allows you to pass in arguments as an array.

• Bind returns a new function, allowing you to pass in a this array and any number of arguments.

## Call
```js
var person1 = {firstName: 'Jon', lastName: 'Kuperman'};
var person2 = {firstName: 'Kelly', lastName: 'King'};
function say(greeting) {
    console.log(greeting + ' ' + this.firstName + ' ' + this.lastName);
}
say.call(person1, 'Hello'); // Hello Jon Kuperman
say.call(person2, 'Hello'); // Hello Kelly King
```

## Apply
```js
var person1 = {firstName: 'Jon', lastName: 'Kuperman'};
var person2 = {firstName: 'Kelly', lastName: 'King'};
function say(greeting) {
    console.log(greeting + ' ' + this.firstName + ' ' + this.lastName);
}
say.apply(person1, ['Hello']); // Hello Jon Kuperman
say.apply(person2, ['Hello']); // Hello Kelly King
```

## Bind
```js
var person1 = {firstName: 'Jon', lastName: 'Kuperman'};
var person2 = {firstName: 'Kelly', lastName: 'King'};
function say() {
    console.log('Hello ' + this.firstName + ' ' + this.lastName);
}
var sayHelloJon = say.bind(person1);
var sayHelloKelly = say.bind(person2);
sayHelloJon(); // Hello Jon Kuperman
sayHelloKelly(); // Hello Kelly King
```
Un prototype est une propriété dans une fonction qui pointe vers un objet 

Lorsqu'on utilise new -> il faudrait changer l'objet par new
## Filter/Map/Reduce
1) Am I transforming an array into another array
just by removing some elements? Use .filter

2) Am I transforming an array into another array? Use .map

3) Am I transforming an array into something other than another array? Use .reduce


## Js arrow : 

(response) => response.data.items
({data}) => data.items


onClick={this.handleReset.bind(this, 'playerOne')}
onClick={()=>this.handleReset('playerOne')}>
