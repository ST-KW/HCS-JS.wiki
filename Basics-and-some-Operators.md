### Basics

    console.log("Hello World!");
    consle.log("Hello World!");
    Console.log("Hello World!");
    console.log(Hello World!);
    console.log('Hello World!'); // both works ' or " but don't mix works
    console.log("Hello World!") // ; is optional

    console.log("Hello World!");
    console.log("How are you?");
    console.log("Fine. Thanks.");

Output is:

    Hello World!
    How are you?
    Fine. Thanks.

### Variables

A Variable is something like a Container e.g. for Numbers, Text. (https://de.wikipedia.org/wiki/Variable_(Programmierung))
A - Z, a-z, 0-9 and _ // Sysle is CamelCase (https://de.wikipedia.org/wiki/Binnenmajuskel#Programmiersprachen)

    var myName = "ST"; // variable with text content ST
    var number = "23"; // variable with text content 23
    var number = 23; // variable with content number 23

### Comments

    /* 
       Multi line comment.
    */

    // Single line comment.

    var myName = "ST";
    console.log(myName); // Comment

###

    /* 
       Math operators
        + - * / 
        % (Modulo)
    */

var a = 7;
var b = 3; 

var sum = a + b + 5 * 2; // JS hält sich an Punktrechnung geht vor Strichrechnung und geht dann von links nach rechts.

// Wie verhält sich Modulo?

//console.log(sum);

// Show all simple operations

var sum = a + b;
console.log(sum);

var sub1 = a - b;
console.log(sub1);

var sub2 = b - a;
console.log(sub2);

var diff1 = a / b;
console.log(diff1);

var diff2 = b / a;
console.log(diff2);

var mul = a * b;
console.log(mul);

var mod = a % b;
console.log(mod);

###

// concatenation / Verkettung

// +

var pre = "Hello I'am "
var firstName = "ST";
var lastName = "KW";
var after = "!"
var fullName = firstName + " " + lastName;
var all = pre + fullName + after;

console.log(all);
console.log("Hello I'am " + fullName + "!");

###

// concatenation / Verkettung

// +

var pre = "Hello I'am "
var firstName = "ST";
var lastName = "KW";
var after = "!"
var fullName = firstName + " " + lastName;
var age = 40;
var job = "artist";
var sayHello = pre + fullName + after;

console.log(sayHello);

console.log(sayHello + " I'am " + age + " years old and I work as an " + job +".");

###

/* 

Comparison

== Equality
!= Difference
>
>=
<
<=

*/

var a = 10;
var b = 5 + 5;

var result = a == b;
console.log(result);

var result = a != b;
console.log(result);

###

// if statements

var age = 39;

if (age >= 40) {
  console.log("Hey, you are old!");
} else {
  console.log("Hey, you are young!");
}

console.log(".................");
console.log("End.")

###
// Exercise: Show the biggest number.

var a = 5;
var b = 23;
var c = 42;

if (a > b) {
  //console.log(a);
  var max = a;
} else {
  //console.log(b);
  var max = b;
}

/*
if (max > c) {
  console.log(max);
} else {
  console.log(c);
}
*/

// a little bit smarter

if (c > max) {
  max = c;
}

console.log(max);

###

/* 

 Logical operators

 && (and) || (or)

*/

## Links
* https://hamburgcodingschool.com/en/courses/learntocode-js-3/
* https://repl.it/
* https://github.com/hamburgcodingschool/L2C-1908
* https://tiobe.com/tiobe-index/ // most used programming languages
***

