Welcome to the -react-js wiki!

Classes , Properties and Methods

* properties are like "variables attached to classes/objects".

```javascript
constructor () {
this.myProperty = 'value'
}
myproperty = 'value'

```
* Methods are like functions attached to classes objects 

```javascript
myMethod()
{...
}

myMethod = () => {...}
```
* syntax for next gen js 

```
class Human {
gender = 'male';

printgender = => {
   console.log(this.gender);
}
}
class Person extends Human{
    name = 'Max';
    gender = 'female';
printmyname = () => {
console.log(this.name);
}
}
const person = new person();
person.printMyname();
person.printmyname();
```
Spread and Rest operator 

* Spread - used to split up array elements or object properties

```
const newArray = [...oldArray 1,2]
const newObject = {...oldObject , newProp:5}

```
* Rest - used to merge a list of function arguments into an array 

```
function sortargs(...args){
return args.sort();
}
```

const number = [1,2,3];
const newNumbers = [...numbers,4,5];
console.log(newNumbers);

* Now for objects 

consider last programs js objects i.e
```
const person ={
      name :'Max'
};

const newPerson = { //newobject
//spread operator ...person,
args:28
}
console.log(newPerson);

```
* For functions 
```
const filter = (...args) =>{
return args.filter(el===1);
}
console.log(filter(1,2,3));
```
* Destructuring - easily extract array elements or object properties(single ele or prop) and storing them in variables.

1) Array destructuring 
```
[a,b] = ['Hello','Max']
console.log(a); //hello
console.log(b); //max

const numbers = [1,2,3];
[num1,num2] = numbers;
console.log(num1,num2);
//pulling 1,2 from the array numbers 
```

2) Object Destructuring 

```javascript
{name} = {name :'Max',age:28}  //name- property name
 console.log(name) //Max
 console.log(age)//undefined
```

* Reference and Primitive type reference 

```javascript
const numbers =1; //Primitive type
const num2 = number; //
console.log(num2);
```
In object, copies the pointer and points to enact same object in memory as Person does 
```
const person = {
name: 'max'
};
const secondperson = person;
person.name = 'mani'
console.log(secondperson);
```javascript
Another way which not only points but actually copies

* object and arrays are reference type if we reassign them you are copying the pointer not the value therefore the 
  real copying is to create new object then copy properties .

```
const person = {
name: 'max'
};
const secondperson ={
... person
};

person.name = 'mani';
console.log(secondperson);
```


* Refreshing array functions

```javascript
const numbers = [1,2,3];
const doubleNumArray = numbers.map ((num) => {
return num *2;
});
console.log(numbers);
console.log(doubleNumArray);

```

