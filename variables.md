# Working with Variables

Numeric variables may be declared at the beginning of a book file and used throughout the book.  They may be set to a definite value or be set to randomize the number on page load.

If you are using variables, you must have a `!bookVariables` environment as the first environment in your book file. Each book can have its own book variables that can be used throughout the document. It is strongly recommended to begin variable names with a percent sign, `%`, since Klein uses pure text replace to swap variable names for their values, and it is unlikely that you will start any non-variable text with a percent sign.  Each variable must have an unique name such as `%x` or `%y` as every instance of the name will be replaced by it's value. 

Book variables are not mandatory, but if you choose to use them, this directive must placed at the start of the file.

## Setting up the variables environment

A variables environment is started with `!bookVariables` directive and ended with an `!endBookVariables` directive.

## The `!var` directive 
To declare your book variables, the `!var` directive must be used within the variables environment.

The declaration follows one of two formats: 

`!var uniqueName:minimumValue:maximumValue:decimalPrecision`

`!var uniqueName:value`

The first format creates a randomized book variable within in the specified range and decimal precision. The second format simply creates a book variable with a value, the value can either be a numeric value or an equation. The equation can contain previously declared variables. 

For example, if you want a book variable named `%x` with a minimum value of 1, maximum value of 10, with a decimal precision of 2, the syntax is as follows.

`!var %x:1:10:2`

A full example using both formats can be seen below.

```
!bookVariables

	!var %x:1:10:2
	!var %y:10:100:3
	!var %z: %x + %y

!endBookVariables
```

This will create variables with the names `%x`, `%y`, and `%z`. `%x` will have a minimum value of 1, maximum value of 10, with a decimal percision of 2. `%y` will have a minimum value of 10, maximum value of 100, with a decimal percision of 3. `%z` will be the addition between `%x` and `%y`

All randomizations occur on webpage load. 

## Using variables in text

When you are writing text that students will see, you simply refer to your variables by name and they will be replaced by their values on page load.  For example, if you have a variable `%x` whose value on page load happens to be 3.2, you may have a line of text that says:

`The value of x is %x`

Upon page load, the student will see: "The value of x is 3.2".

Variables display in MathJax as well, so in this example an equation such as $y = 2^{%x}$ will render with 3.2 in the exponent.

## Inline equation using variables

It is possible to show the resulting value from an equation anywhere within the document by using the following syntax within text. 

`eqn:{your equation [, assign variable]}`

This will be rendered as the resulting value of the equation, and can be optionally saved as a book variable. 

An example can be seen below.

```
This is some text. The voltage of the battery is eqn:{%x / %y, %z}V.
```

If `%x` was assigned a value of 10 and `%y` was assigned a value of 2, a new book variable called `%z` will be created with a value of 5.

On the webpage it will appear like below

>> This is some text. The voltage of the battery is 5V.