# Multiple Choice: the `!multipleChoice` and `!endMultipleChoice` directives

Each multiple choice question must begin with `!multipleChoice correctChoice id [: question text]` and end with `!endMultipleChoice`. 

In between these two directives, the `!option` directive is used to produce the options present within the multiple choice question, see the `!option` directive below for more details and full examples.


## `!option` directive

Within the multiple choice directives, you may have as many options as you like, they will be automatically be numbered serially starting from 1. 

To create an option use the following syntax.

`!option some text` 

In the options text, declared variables and equations can be used. See inline equations above for details of use. 

A full multiple choice example is as follows. 

```
!multipleChoice 1 multi1 :what is 1+2?
		
	!option yes 

	!option no 

	!option %x

	!option eqn:{2*%x}

!endMultipleChoice 

```

Assuming `%x` has been randomly assigned the value of 1.1, this will create a multiple choice question with a question text of 'what is 1+2?' with an id of 'multi1', correct answer of '1' or 'option 1', and the following options: 'yes', 'no', '1.1', and '2.2'.

Visually on the webpage the multiple choice question will look something like this: 

```
what is 1+2?
o yes
o no
o 1.1
o 2.2 
```

Note: it is possible to set the correct option outside of the number of available options, when this occurs, whenever you check the answer using How Did I Do, it will always appear as incorrect.