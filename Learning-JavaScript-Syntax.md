One of the biggest stumbling blocks for beginners to programming is that they don’t know enough about programming to know what a good learning resource for programming actually looks like. As a result, most self-driven learners spend much of their time shooting in the dark to find resources that work for them.

This document sets out to overcome that problem by laying out a learning path consisting of curated resources to help learners reach critical skill development milestones.

This learning path is primarily designed for beginners to JavaScript with the long term goal of building on Bitcoin. With that being said, this document should be helpful to anyone looking to learn JavaScript for more general web development purposes. No assumptions are made regarding prior programming experience, and some resources and skill development milestones may be unnecessary for some learners.

Additionally, this document exists as a larger effort to help people learn to build for themselves on Bitcoin. To see more on this effort, and to find additional learning paths developed to help individuals learn to build for themselves, see the Getting Started Building on BSV document: [The Building on BSV Learning Path](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/The-Building-on-BSV-Learning-Path)

## The Skill Development Path

### Major Milestones
These milestones are generally organized in order of beginner resources to intermediate resources, however, due to the nature of programming, it can often be helpful to take lessons in a different order. As such, we generally recommend that you start at the top and work your way down, but if you get stuck, feel free to move on to another milestone and return at a later time.

Many resources will also assume knowledge about certain milestones out of the order they are provided in below. If you encounter this, it is often best to continue working with the same resource if you can, and if you get stuck, to look for earlier resources by the same author or provider to see how they introduce the topic they assume as a prerequisite for the current skill.

In many cases, it is best to just follow along with the lesson even if you don’t understand what is being done to establish "hooks" that you can later connect with as you learn more about programming and JavaScript syntax.

* [What is Programming?](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#what-is-programming)
* [JavaScript Statements and Expressions](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#javascript-statements-and-expressions)
* [Comments](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#comments)
* [Variables, Constants, and Literals](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#variables-constants-and-literals)
* [Basic Operations](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#basic-operations)
* [Functions](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#functions)
* [Objects](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#objects)
* [Arrays](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#arrays)
* [Strings](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#strings)
* [Conditionals — If, Else, Else if](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#conditionals--if-else-else-if)
* [Loops](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#loops)
* [Classes](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#classes)

We also provide additional [helpful resources](https://github.com/It-s-A-Draft/Build-on-Bitcoin-SV/wiki/Learning-JavaScript-Syntax#helpful-resources) at the end of the document.

### What is programming?
From the Wikipedia article on [Computer Programming](https://en.wikipedia.org/wiki/Computer_programming):
> Computer programming is the process of designing and building an executable computer program to accomplish a specific computing result or to perform a specific task.

Put more simply, programming is writing a set of instructions for a computer to perform automatically. JavaScript, the primary focus of our efforts, is a programming language used in web browsers and to make web pages (aka the "front-end") more interactive and "app-like" and on web servers to orchestrate how a web site functions (the "back-end").

For more information, here are some great beginner friendly videos to help you get grounded as you begin learning to program:

A fantastic introduction to computer science in general, by a truly excellent lecturer. The first in a larger course that covers 1. the C programming language, 2. arrays and sorting algorithms, 3. computer memory, 4. data structures, 5. HTTP, HTML, and CSS, 6. the Python programming language, 7. the Flask web framework in Python, 8. SQL databases  
[Youtube - Computational Thinking & Scratch - Intro to Computer Science - Harvard's CS50 (2018)](https://youtu.be/F0WoVEr0-44?list=PLWKjhJtqVAbmGw5fN5BQlwuug-8bDmabi) - 1:10:34

An informal, high level monologue on the question, "what is programming?"
[Youtube - What is programming? - The Coding Train](https://www.youtube.com/watch?v=AImF__7FyzM) - 11:08  

### JavaScript Statements and Expressions
Statements and expressions are the basic building blocks of a program. An expression is a syntactic unit that represents something in the program, like a person's age (a number), or their user name (a string of text). Generally speaking an expression is something in a program that can be reduced down to a value. A statement on the other hand is a syntactic construct that tells the program to perform an action, like "Write to a file" or "add two numbers and save the sum to a variable". Statements will generally contain expressions within them, but not always.

An easier way to think of statements and expressions: A statement DOES something, while an expression IS something. Let's look at a simple example to illustrate this:

```javascript
sum = 2 + 3;
sum;
```

The first line of code adds two numbers (2 and 3) and assigns the answer (using the = operator) to the variable `sum`. This makes it a statement, specifically because of the assignment operation that takes place. The `2 + 3` on the right side of the = operator is an expression (within the statement) because it evaluates to (or expresses) a THING. In this case it expresses `5`. The second line is also an expression that evaluates to `5`, although it's not very useful in this program because we're not doing anything with it yet!

Take note that each statement in JavaScript (and other languages modeled off of C/C++ syntax) ends with a semicolon (;). Multi-line statements are possible, and encouraged, if the statement is too long to comfortably fit on one line of text.

Don't worry if you don't yet know what a variable or an operator is, they'll be explained later in this document. Once you gain familiarity with JavaScript syntax these concepts should become much clearer.

### Comments
Almost all programming languages provide a syntax to allow programmers to mark parts of source code files to be ignored during program execution. This is useful for embedding notes and documentation within a program's source code. Often overlooked when writing code, comments can provide provide a great deal of value to the original programmer (who may not remember why they wrote the code certain way) or to other programmers who wish to use the your code in their own projects. Comment can also be used to temporarily remove lines of code from a program without actually deleting them.

In JavaScript comments come in two variety: single-line and multi-line. Single-line comments are begin with two slashes `//`. The remainder of the line is ignored when executing the program. Examples:

```javascript
sum = 1 + 2; // Adding two numbers and storing them to the sum variable

// this entire line is a comment
```
Multi-line comments are useful when you have more than a few lines to comment and you don't want to put a double slash in front of every line. Use `/*` to begin a multi-line comment, and `*/` to end it. Everything between those two tokens will be ignored when the program executes. Examples:

```javascript
/* This is a good place to document what
   my program does. I might also keep a log of changes
   to the code as I fix errors. */

// comment out some lines of code until later
var websiteName = "Github";
/*
var day = "Tuesday";
var age = 30;
var pi = 3.14159; // I hope this is close enough
*/
```

### Variables, Constants, and Literals
The programs you write don't just represent instructions to be carried out by a computer, they also represent the data used by those instructions. Variables and constants are labels (such as `name`, `amount`, or `PI`) in a program to represent, or point to, that data wherever it is stored in computer memory. Variables can change their value many times while a program is running, making them extremely useful for storing the result of expressions. Constants are similar, but once they are created and assigned an initial value they cannot be changed, otherwise the program will result in an error. This is by design - you wouldn't want to change the value of PI accidentally while your program is running. Literals are actual values written into the source code, such as the integer `5`, the decimal number `3.14159`, or the text string `"A Tale of Two Cities"`.

Example of declaring a variable and then assigning a value:
```javascript
var heightInches; // heightInches evaluates to UNDEFINED
heightInches = 6.0; // Now it evaluates to 6.0
var binaryNumber = 0b01001110; // binary representation of 78
var colorwhite = 0xffffff; // hexadecimal representation of 16777215
```
The first line uses the `var` keyword to tell the interpreter that you're creating a new variable. Following the keyword is the name of the variable. It doesn't have a value associated with it yet. In fact if you were to evaluate the expression `heightInches` the JavaScript interpretor would tell you that it is UNDEFINED. The second line of code is an assignment statement. The equals (=) sign tells the program to store the literal decimal value `6.0` into the `heightInches` variable. Evaluating it now would give you back that same value.

Note that numerical literals can be written in either base-10, base-2 (binary) or in base-16 (hexadecimal, often just called "hex") by prepending "0b" or "0x" to the literal. This way the literal value `10` is 10 while the literal `0b1101` is 13 and `0x10` is 16. For more information on binary and hexadecimal numbers, refer to [this page](http://www.steves-internet-guide.com/binary-numbers-explained/).

You can also initialize a variable at the same time that you declare it:
```javaScript
var favoriteColor = "blue";
var shoeSize = 8;
```
Here two variables were declared and initialized at the same time. The string `"blue"` and the integer `8` are both literals in this code.

You're fairly free to choose whatever name you want for variables, but there are some rules you will have to follow:
* Names can contains letters, numbers, the underscore characters ('_'), and dollars signs ('$').
* They must begin with a letter, underscore, or dollar sign - names cannot start with numbers.
* Names cannot be a JavaScript keywords.

Variable names ARE case sensitive, so the variable `Address` is different from the variable `address`. If you want to use a compound word as a variable name (`walletaddress` for example), capitalizing the first letter of each word after the first makes for easier reading (`walletAddress`) - this style is sometimes referred to as "camel case".

JavaScript is a "loosely typed" language, meaning that variables are not restricted to only holding values of a particular type, such as integers, decimal number, or strings. You can assign an integer to a variable in one statement, and then assign a string to it on the very next line of code.
```javaScript
var favoriteNumber = 7;
favoriteNumber = "seven";
```
So far these examples have used two common types found in JavaScript - `number` and `string`. A third type you should know about is the `boolean`. Booleans are a type that represent either TRUE or FALSE and are commonly used in boolean expressions - in fact every boolean expression must evaluate to either the JavaScript value `true` or the value `false`. We'll cover these types of expressions later when we look at boolean operators.

Constants are like variables except that their value can't change once they're declared and initialized. Use the `const` keyword to create them:
```javaScript
const GRAVITY = 9.8; // meters/sec^2
const PI = 3.14159;
PI = 3.14; // Error! Can't change a constant.
```
A common practice is to CAPITALIZE the names of constants so that it's clear that they are constant values when they're used in expressions elsewhere in your JavaScript code.

### Basic Operations
We'll begin the basic operations by looking at the assignment operator and the four basic arithmetic operators for addition, subtraction, multiplication, and division.

#### **Assignment**
The assignment operator `=` evaluates the expression on the right side and stores it in the variable on the left.
```javaScript
var heightInFeet;
var heightInInches;
heightInFeet = 5.9; // heightInFeet now contains the value 5.9
heightInInches = heightInFeet * 12.0; // heightInInches now contains the value 70.8
```
The expression on the left side of the assignment operator MUST be a variable, with exception that it can be a constant being initialized. The right side expression can be any valid combination of variables, constants, and literals.
```javaScript
6 = 7; // Error! You can't assign to a literal
const MILES_TO_KM = 1.609;
MILES_TO_KM = 1.61; // Error! This is a constant.
```

***

#### **Addition**
The addition operator `+` sums the two numerical expressions (or operands) on either side. No surprises here. Addition is commutative so `a + b` is the same as `b + a`.

```javaScript
var a = 3 + 5; // a now equals 8
var b = 2.3 + 1.1; // b now equals 3.4
var c = 5;
c = c + 1; // now c equals 6
```
The addition operator can also be used to concatenate strings.
```javaScript
var firstName = "George";
var lastName = "Washington";
fullName = firstName + " " + lastName; // fullName now equals "George Washington"
```
Deep down in their hearts, Booleans are really just numbers used to represent TRUE and FALSE, so feel free to use them in mathematical expressions if you really want. `true` is coerced to the numerical value `1` and `false` is coerced to `0`.

You can also concatenate a string and a number using the `+` operator. JavaScript will first coerce the number into a string representation and then concatenate.
```javaScript
var street = "Route " + 66; // street now equals "Route 66"
var age = "3" + 3; // age now equals "33"
var points = 9 + "9"; // points now equals "99"
```

***

#### **Subtraction**
The subtraction operator `-` subtracts the operand on the right from the operand on the left, just like you would expect. Unlike the `+` operator, it doesn't work on string operands UNLESS they can be coerced into a numerical value, otherwise it will return the special value `NaN` which stands for "Not a Number" and is JavaScript's way of telling you that you used a non-numerical value when a numerical one was needed.

```javaScript
var bankBalance = 100.0; // payday!
bankBalance = bankBalance - 20.0; // dinner with friends, bankBalance now equals 80.0
bankBalance = bankBalance - "10.0"; // this works! bankBalance now equals 70.0
bankBalance = bankBalance - "pizza"; // JavaScript isn't that smart! Now your balance is NaN
var cookies = 12;
cookies = cookies - 1; // I needed a snack
```
Note that the `bankBalance` variable appears on both sides of the `=` operator in several of the above lines. The expression on the right side is evaluated using the current value of `bankBalance`, then `bankBalance` is updated with that value, which is used in subsequent expressions using that variable. Later on we'll see an easier way to write those last three lines that involves a lot less typing.

***

#### **Multiplication**
JavaScript uses the asterisk `*` as the multiplication operator. It will multiply the two operands on either side together, and since multiplication is commutative it doesn't matter which operand is on which side.

```javaScript
var priceEach = 2.50;
var numberSold = 20;
var netIncome = priceEach * numberSold; // netIncome equals 50.0
netIncome = numberSold * priceEach;
```
You can't use the `*` operator with strings, at least not in JavaScript.

***

#### Division
The division operator `/` divides the operand on the left (the dividend) by the operand on the right (the divisor) and returns the quotient (as a decimal if there is any remainder). You can also think of the left operand as the numerator and the right operand as the denominator in a fraction. 

```javaScript
var numberOfDiners = 5;
var totalTip = 27.0;
var tipPerDiner = totalTip / numberOfDiners; // tipPerDiner equals 5.4
```

***

#### Modulus
The modulus operator `%` is closely related to the `/` operator. It performs a [modulo operation](https://blog.mattclemente.com/2019/07/12/modulus-operator-modulo-operation.html), dividing the dividend by the divisor and returning the remainder as a whole number.

```javaScript
var totalEggs = 75;
var leftOverEggs = totalEggs % 12; // equals 3, since 12 * 6 equals 72
var wholeDozens = (totalEggs - leftOverEggs) / 12; // equals (75 - 3) / 12
```
##### An Aside on Operator Prededence

The last line of code in the previous example demonstrates multiple operators in a single expression, and grouping sub-expressions using parentheses to control the order of evaluation. In the example above, the assignment operator is at the lowest precedence, so it's executed last - this makes sense because JavaScript has to finish computing what value that's going to be assigned. The next step up in precedence, from the example, is `-`. The `-` and `+` operators are at the same precedence, so in an expression such as `2 + 6 - 3.5 + 0.1` the operators would be evaluated left-to-right. Higher in precedence are the `*`, `/`, and `%` operators. In the expression `5 * 6 + 2 / 0.5`, JavaScript would first evaluate the higher precedence operators left-to-right. JavaScript would first evaluate `5 * 6` (30) and then `2 / 0.5` (4), then execute the lower precedence `+` operator to evaluate `30 + 4` to give the final answer of 34. But what if you wanted to multiply `5` by `6 + 2` and then divide that by `0.5`? That's where the parenthesis, also known as the grouping operator, is used. It has the highest precedence, instructing JavaScript to evaluate the expression inside of it before evaluating anything outside. Parenthesis can be nested - the deepest nested one is evaluated first, then the next deepest, etc.

Example:
```JavaScript
var x = 1 + 2 * 3 - 4 / 5; // equals 1 + 6 - 0.8, or 6.2
// use parenthesis to override default operator precedence 
var y = (1 + 2) * (3 - 4) / 5; // equals 3 * -1 / 5, or -0.6
// nested parenthesis
var z = (1 + (2 * (3 - 4))) / 5;
// z = (1 + (2 * (-1))) / 5
// z = (1 + (-2)) / 5
// z = -1 / 5
// z = -0.2
```

Refer to [this Mozilla.org document](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence#tabled) for a full operator precedence list.

***

#### Exponentiation
The exponentiation operator `**` is very powerful, and has a higher precedence than `*` and `/`. It raises the operand on the left (the base) to the power of the operand on the right (the exponent).
```javaScript
var a = 2**3;   // equivalent to 2 * 2 * 2, or 8
var b = 9**0.5; // equivalent to square root of 9, or 3
var c = 4**-2;  // equivalent to 1 / (4**2) or 0.0625
var d = 1234567**0; // equals 1
var e = 6 * 3**2; // equals 54
```
See [here](https://mathinsight.org/exponentiation_basic_rules) for an overview of the rules of exponentiation.

***

#### Increment and Decrement
Often when writing software you will need to increment (add 1) or decrement (subtract 1) a numerical variable, especially when utilizing arrays and loops in your code. We'll cover those topics later in this guide, but it will help to know the increment `++` and decrement `--` operators beforehand.

You've already seen how to increment and decrement using the `+` and `-` combined with assignment `=`:

```javaScript
var counter = 0;
counter = counter + 1; // counter now equals 1
var piecesleft = 5;
piecesleft = piecesleft - 1; // piecesleft now equals 4
```

Using `++` and `--`, the above code can be rewritten:

```javaScript
var counter = 0;
counter++; // add 1 to the current value of counter and assign that sum back to it
var piecesleft = 5;
piecesleft--; // subtract 1 from the current value of piecesleft and assign the new value back to it
```
That's a lot less typing! The increment and decrement operators can also be used in more complex expressions. We'll look at some examples in a moment but first you need to know that there are postfix and prefix versions of each of these operators:

```javaScript
var a = 0;
a++; // postfix version. a equals 1 now
++a; // prefix version. a equals 2 now
a--; // back down to 1
--a; // the circle of life
```
The difference between the postfix and prefix versions is in when the variable is evaluated for the larger expression. The prefix versions increment the variable and then evaluate its new value. The postfix versions evaluate the old value first, then increment the variable. These examples should clarify:

```javaScript
var a = 5;

var b = 10 + a++; // b equals 15, and a is incremented to 6
/* The above line is equivalent to the following lines:
var b = 10 + a;
a = a + 1;
*/

var c = 20 + --a; // a is decremented to 5, and c equals 25
/* The above line is equivalent to the following lines:
a = a - 1;
var c = 20 + a;

// operator precedence
var exp = 2;
var answer = 5**exp++; // answer equals 25, and exp is now 3;
```
As demonstrated by the last example above, the increment and decrement operators have a higher precedence than `**`, as well as `*`, `/`, `+`, and `-`.

Note: Increment and decrement also work on decimal values, however it's more common to seem them used with variables counting integer values.

***

#### More Assignment Operators

In addition to the regular assignment `=`, there are several others to simplify operating on a variable:

Operator | Example | Equivalent to
---------|---------|--------------
+= | `x += 2;` | `x = x + 2;`
-= | `x -= 2;` | `x = x - 2;`
*= | `x *= 2;` | `x = x * 2;`
/= | `x /= 2;` | `x = x / 2;`
%= | `x %= 2;` | `x = x % 2;`
**= | ` x **= 2;` | `x = x ** 2;`

Note that `x += 1;` is equivalent to `x++;`, however only `x++` can be used in a larger expression.

***
#### Boolean Operators
Up until now, all of the operators used in expressions have been used to for arithmetic (leaving aside the alternate use of the `+` operator to append strings). There is another set of operators used for creating and evaluating Boolean expressions. All Booleans expressions have to evaluate to either `true` or `false`, by definition.

Operator | Name | Example Expression | Explanation
---------|------|--------------------|------------
< | Less Than | a < b | Evaluates to `true` if a is less than b, otherwise it's `false`. 'Less than' means numerically less than, if a and b are numerical values. If they are strings, then a string comparison is performed on the two operands. If one operand is a string and the other a number, then `<` always evaluates to `false`. Boolean operands will themselves be coerced to integers (`true` is 1 and `false` is 0) before evaluating.
<= | Less Than or Equal To | a <= b | Same as above, but also `true` if the operands are equal.
&gt; | Greater Than | a > b | Evaluates to `true` if a is greater than b, otherwise it's `false`. The same rules about operator type apply.
&gt;= | Greater Than or Equal To | a >= b | Same as above, but also `true' if a equals b.
== | Equal | a == b | Evaluates to `true` only if a equals b. This comparison is "lenient" in that it will perform a type conversion, for example to compare the literal `2` to the string `"2"`. An empty string or one that can't convert to a numerical type will be converted to `0`.
!= | Not Equal | a != b | The inverse of `==`, i.e. evaluates to `true` only if a does not equal b
=== | Identity | a === b | This is the strict equality operator. No type conversion will be performed, therefore `2 === "2"` evaluates to false.
!== | Non-Identity | a !== b | The inverse of `===`. Evaluates `true` if a and b are not equal.
&& | Boolean AND | a && b | Evaluates to `true` if both the left and right operands evaluate to `true`, otherwise `false`. Using this operator with non-Boolean operands won't be covered here.
&#124;&#124; | Boolean OR | a &#124;&#124; b | Evaluates to `false` if both the left and right operands evaluate to `false`. If at least one of them is `true` then this operator evaluates to `true` as well.

Boolean operators can be combined with themselves and mathematical operators to create more complex expressions:
```JavaScript
var a = 10;
var b = 7;
var c = 12;
var d = 3;

var myboolean = (a - b)  < (c / d)  && (a + b)  != (c * d);
//              (10 - 7) < (12 / 3) && (10 + 7) != (12 * 3)
//              (3)      < (4)      && (17)     != (36)
//                             true && true
// Therefore myboolean equals true
```
A note about operator precedence: the equality/inequality comparison operators `==`, `!=`, `===`, and `!==` have a lower precedence than the greater than/less than operators `<`, `>`, `<=`, and `>=`, which themselves have a lower precedence than the arithmetic operators. In the example above parenthesis were used to group the mathematical expressions for readability, not change the order of evaluation.

#### Ternary Operator
The ternary operator (aka the conditional operator) `?:` is used to evaluate between two values based on a Boolean expression. The general form is &lt;boolean expression&gt; `?` &lt;true value&gt; `:` &lt;false value&gt;. The boolean expression is first evaluated; if it's `true` then the whole conditional operator evaluates to the &lt;true value&gt; expression. If `false` it evaluates to &lt;false value&gt;.

```JavaScript
var waterTemperature = 40; // Fahrenheit
var waterState = waterTemperature <= 32 ? "solid" : "liquid"; // waterState equals the string "liquid"
waterTemperature -= 15;
waterState = waterTemperature <= 32 ? "solid" : "liquid"; // now it's "solid"
```

#### Bitwise Operators

### Functions

### Objects

### Arrays

### Strings

### Conditionals — If, Else, Else if


### Switch Statements


### Loops


### Classes


## Helpful Resources
### References:
Mozilla.org  
An all round good JavaScript reference as well as source of tutorials.  
https://developer.mozilla.org/en-US/docs/Web/JavaScript

w3schools.com  
A JavaScript searchable function reference.  
https://www.w3schools.com/JSREF/jsref_reference.asp

### Self-directed Lessons:
freecodecamp.org  
Made for beginners, focused on syntax. Lessons are short, with short skill tests at the end of each lesson. We recommend starting with their JavaScript course, "JavaScript Algorithms and Data Structures" Certification as a foundation for building on BSV. In time, their "Responsive Web Design" and "Front End Libraries" Certifications are also very useful for front-end work, while the "APIs and Microservices" Certification is useful for understanding back-end concerns.  
https://www.freecodecamp.org/

w3schools.com  
Made for beginners, focused on syntax and front-end JavaScript development. Like freecodecamp.org, lessons are short, with short skills tests at the end of each lesson. While w3schools lessons are high quality, they do assume a background knowledge in HTML and CSS. If you do not have this background knowledge, we recommend starting with freecodecamp.org instead.  
https://www.w3schools.com/js/

### Video Courses:
Code! Programming with p5.js  
Made for beginners, focused on JavaScript syntax. Consists of short videos, and is built around programming with the p5.js library.  
https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA

Introduction to JavaScript for Developers
This series if made for programmers with some experience but who may not be familiar with the syntax and object model of JavaScript.
https://www.youtube.com/playlist?list=PLqq-6Pq4lTTYFJxC9NLJ7dSTI5Z1WWB6K

JavaScript Scopes and Closures in Depth
A follow-up series to "Introduction to JavaScript for Developers", concentrating on the concepts of scopes and closures in the JavaScript environment. Advanced.
https://www.youtube.com/playlist?list=PLqq-6Pq4lTTZ_LyvzfrndUOkIvOF4y-_c

JavaScript Objects and Prototypes in Depth
Another follow-up series to "Introduction to JavaScript for Developers", this time going into more details about how JavaScript objects work and how they differ from other languages.
https://www.youtube.com/playlist?list=PLqq-6Pq4lTTaflXUL0v3TSm86nodn0c_u
