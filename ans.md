# Answer boxes using the !ans directive

Answer boxes are currently only available as text or numeric input boxes. There are two ways to create an answer box: either as a text or a numeric box.

Text answer boxes match the answer string directly.  The syntax is:

`!ans textToMatch id`

To create a numeric answer box, you specify the answer with a colon separated string.  The string always begins with "numeric", then the numeric nominal answer, then either the string "absolute" or a tolerance on the nominal answer. You may replace the numeric nomial answer with an equation surrounded by round brackets.  It looks like this:

`!ans numeric:2:absolute id`

This will be an answer box essentially identical to `!ans 2 id`.  It matches the number "2" exactly, and will mark anything else wrong.

`!ans numeric:2:0.1 id`

This will be an answer box that matches any number between 1.9 and 2.1, inclusive. 

`!ans numeric:(%x + %y + 2):0.1 id`

This will be an answer box that accepts the result of the equation `%x + %y + 2`, if `%x` and `%y` are book variables that were randomly assigned values of '1.1' and '2.2'. The answer box will accept any number between 5.2 and 5.4, inclusive.

 In general, it is `!ans numeric:nominal:tolderance id`.  The algorithm used is:

`if(Math.Abs(answerBoxValue-nominal) <= tolerance)` then it is marked correct, otherwise it is marked wrong.