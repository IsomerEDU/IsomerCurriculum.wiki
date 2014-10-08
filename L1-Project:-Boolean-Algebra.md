### Boolean Algebra

Boolean algebra is a subset of algebra, in which each variable can only have a value of 1 or 0. Boolean algebra is a more abstract form of of what we will be calling **conditional logic** in this class.

**Conditional Logic:** A variety of true and false conditions that evaluate down to a single true of false results.

You are already familiar with **conditional logic**, every time you use an if statement, the entire statement is reduced to a single true or false value.

For this project you will need to plug in the values for each variable, and then simplify the entire statement down to a single boolean. For example:

```Javascript
var a = true;
var b = false;
var c = true;
var d = true;
var e = true;

//what will the value of result be?
var result = a || b || c && (d || e);
```

Here is one possible correct solution:

```Javascript
result = true || false || true && (true || true);

//I'm going to simplify the section with the parenthesis first
result = true || false || true && true;

//the middle false will be canceled out, because it's immediated OR'd with a true
result = true || true && true;

//the left side has been simplified as much as possible, but the right side can still be simplified more
result = true || true;

//and now our answer
result = true;
```

Please show your work. Obviously you could just run the code, but you'd only be hurting yourself! Feel free to use pen and paper or a text editor, but try to simplify sub-sections of the problem, and only do one step at a time.

Also keep in mind that _AND_ takes precedence over _OR_ in the order of operations in javascript.

#### Problem 1

```Javascript
var a = false;
var b = false;
var c = true;
var d = true;
var e = false;

//what will the value of result be?
var result = (a || b) || c && (d || e);
```

#### Problem 2

```Javascript
var a = true;
var b = true;
var c = false;
var d = true;
var e = false;

//what will the value of result be?
var result = (a && b && c) && (d || e);
```

#### Problem 3

```Javascript
var a = true;
var b = false;
var c = true;
var d = true;
var e = true;
var f = false;
var g = false;
var h = false;

//what will the value of result be?
var result = ((a && b || c) || (f || g && h)) && (d || e);
```

#### Problem 4

```Javascript
var a = true;
var b = false;
var c = true;
var d = true;
var e = true;
var f = false;
var g = false;
var h = false;

//what will the value of result be?
var result = (a && b || c) || ((f || g && h) && (d || e));
```

#### Problem 5

```Javascript
var a = true;
var b = true;
var c = true;
var d = false;
var e = true;
var f = false;
var g = false;
var h = false;
var i = true;
var j = false;
var k = true;

//what will the value of result be?
var result = ((a && b) && (c || d)) || ((e && f || g) && (h || i || j || k));
```

#### Problem 6

```Javascript
var a = true;
var b = false;
var c = true;
var d = false;
var e = true;
var f = false;
var g = true;
var h = false;
var i = true;
var j = false;
var k = false;

//what will the value of result be?
var result = ((a && b) && (c || d) || (e && f || g)) && ((h || i) && (j || k));
```

#### Problem 7

```Javascript
var a = false;
var b = true;
var c = true;
var d = false;
var e = true;
var f = true;
var g = true;
var h = false;
var i = true;
var j = false;
var k = true;


//what will the value of result be?
var result = (a && b) && ((c && d) || (e && f || g)) && ((h || i) || (j || k));
```

For these last three problems, things are going to get a little different.

One a of the great things about javascript is that it has this concept of falsey and truthey values. This allows us to throw variables that are not booleans into our logic statements. For example:

```Javascript
var myObject = null;

//this is an easy way to only invoke a method call on an object
//if the object is defined. In this case it is null, so the if block
//will not be executed
if (myObject) {
    myObject.someMethodCall();
}
```

The following values are always falsy:

* false
* 0 (zero)
* '' (empty string)
* null
* undefined
* NaN (Not-a-Number)

The following values are always truthy

* true
* 3.14 (any number not 0)
* \[] (any array)
* {} (any object)
* 'my string!' (any non-empty string)

We will now solve the same last three problems, but substitute some of the truthy and falsy values in.

#### Problem 8

```Javascript
var a = true;
var b = [];
var c = true;
var d = false;
var e = 'my string yo!';
var f = false;
var g = {};
var h = false;
var i = true;
var j = 0;
var k = true;

//what will the value of result be?
var result = ((a && b) && (c || d)) || ((e && f || g) && (h || i || j || k));
```

#### Problem 9

```Javascript
var a = 1156;
var b = false;
var c = null;
var d = false;
var e = true;
var f = NaN;
var g = true;
var h = false;
var i = true;
var j = undefined;
var k = false;

//what will the value of result be?
var result = ((a && b) && (c || d) || (e && f || g)) && ((h || i) && (j || k));
```

Finally, javascript has the concept of ternary operators.

The ?: operator can be used as a shortcut for an if...else statement. It is typically used as part of a larger expression where an if...else statement would be awkward. For example:

```Javascript
var now = new Date();
var greeting = "Good" + ((now.getHours() > 17) ? " evening." : " day.");
```

The example creates a string containing "Good evening." if it is after 6pm. The equivalent code using an if...else statement would look as follows:

```Javascript
var now = new Date();
var greeting = "Good";
if (now.getHours() > 17)
   greeting += " evening.";
else
   greeting += " day.";
```

Our final problem will require you to complete the ternary operator using truthy and falsy variables.

#### Problem 10

```Javascript
var a = [];
var b = {};
var c = NaN;
var d = false;
var e = 57;


//what will the value of result be?
var result = (a && b) || (c && d && e) ? 'first string' : 'second string';
```

Congrats! I know that was tedious, but you should now be feeling very comfortable with deciphering exactly what conditional statements are doing.

Pass these problems off with an instructor when you are done. Ask for help if you are feeling stuck.