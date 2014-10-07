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
