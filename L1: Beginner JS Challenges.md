### Problem 1

Write me a while loop that counts up to 10.

### Problem 2

Write me a for loop that uses console.log() to count up to 10. Should be very similar to the previous problem.

### Problem 3

Write me a function called double that takes a single Number parameter and returns twice the value.

### Problem 4

Write me a function call concat that takes a number, and returns a string that places the number inside of it. For example, the function might behave like this:

```Javascript
var result = concat(10);
console.log(result);
//result should now be equal to the string 'I am 10 years old'
```

**Concatenation:** the process of combining strings with other strings, or other variables types then converted to strings. For example:

```Javascript
var result = 'I am ' + 10 + ' times angrier than I was yesterday';
//result will now be equal to 'I am 10 times angrier than I was yesterday', a single string.
```

### Problem 5

Write me a function that calls concat(), but prints the value out 10 times. This will have no parameters.

### Problem 6

Create a function that takes an empty array as a parameter and returns a 5x5 two dimensional array of false values. The result will look like:

```Javascript
var result = [[false, false, false, false, false],
[false, false, false, false, false],
[false, false, false, false, false],
[false, false, false, false, false],
[false, false, false, false, false],
[false, false, false, false, false]];
```

### Problem 7

Write a function that calls the previous function, but uses the .splice() array method to remove the value at index 2 and replaces it with null. The result will look like:

```Javascript
var result = [[false, false, false, false, false],
[false, false, false, false, false],
null,
[false, false, false, false, false],
[false, false, false, false, false],
[false, false, false, false, false]];
```

### Problem 8

Write a function that call the previous function, and console.logs() each of the values in the 2d array.

### Problem 9

Write me a Christmas tree function. The function will take a parameter, and then print out that many lines of stars. For example:

```Javascript

var christmasTree = function() {};
christmasTree(5);

/** The following is printed out to the console:
*
**
***
****
*****
**/
```

### Problem 10

Write me a hailstone sequence. A hailstone sequence works as such:

* If n is even, divide it by 2 to give n' = n/2.
* If n is odd, multiply it by 3 and add 1 to give n' = 3n + 1.
* If n is 1, our program is finished

Bonus: Why do you think this is called a hailstone sequence?

### Problem 11

Write a function that takes a function as another parameter and calls it.

### Problem 12

Write a function that returns and array that counts down by 2, starting at 100;

### Problem 13

Write a function that takes 3 parameters, and returns a string with the results concatenated together.

### Problem 14 

Write a function that takes 3 parameters, and return a random parameter.

### Problem 15

Write a function with the following criteria:

* Takes four parameters
* Multiples the largest parameter by the smallest parameter
* returns the result

### Problem 16

Write a function that returns another function.

### Problem 17 

Write a Christmas tree function like problem 9, but counts down instead of up.

### problem 18

Write a function that takes one parameter and returns true if that parameter is a prime number. It should handle other types such as strings gracefully without crashing.





