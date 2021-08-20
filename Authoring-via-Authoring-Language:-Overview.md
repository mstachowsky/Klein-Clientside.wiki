# Overview

Authoring new content using Klein's authoring language is currently a mix between Markdown and some specific directives that are unique to Klein.

There are two major concepts to understand: Text, directives, and environments.  Text is simply the content that you want to provide to the students.  Directives form the core of the authoring language.  These instruct the parsing scripts on how to modify text for enhanced display or enhanced functionality.  Environments are special directives that can themselves contain other directives, and being within a particular environment affects the display properties of the text and directives within that environment.

## Directives

### Environment Directives

- [[!bookVariables|variables]] - The !bookVariables environment holds all variable declarations.  Ended via !bookVariables.  See [[this page|variables]] for more detail.
- [[!Assignment|Assignment Directive]] - The !Assignment environment holds assignments that can be done by students. See [[this page|Assignment Directive]] for more detail and related environments.
- [[!Book|Setting Up a Book]] - The !Book environment holds the contents that are seen by students.  Ended using !endBook directive.
- [[!Page|Setting Up a Book]] - The !Page environment holds the text of a single page in a book.  All content that students see must be within a !Page, and that page must be within a !Book.  Ended using !endPage directive.
- [[!checkpoint|checkpoint]] - The !checkpoint directive holds all text in a checkpoint, which applies special formatting to make the text within stand out.  Ended using !endCheckpoint directive.
- [[!list and !oList|lists]] - There are two list environments.  !list is an unordered list, !oList is an ordered (numbered) list.  Both are ended via !endList, and both may contain other lists.  See [[lists]] for more details.
- [[!multipleChoice|multipleChoice]] - An environment for defining multiple choice questions. Ended using !endMultipleChoice directive, and includes !option directives for specifying the options in a multiple choice question.
- [[Editor|Editor]] - The editors can be used to easily convert text into Kleins syntax


### Non-Display Directives

A non-display directive is a directive that modifies the underlying components of a book, but may not be displayed as-is.

- [[!var|variables]] - declare a new variable.  See [[this page|variables]] for working with and declaring variables.
- [[!addPage|Setting Up a Book]] - adds a new page from a separate file.  Useful when working with large books
- [[!ans|ans]] - the answerbox directive.  Enables the creation of text and numeric input answer boxes.
- [[!option|multipleChoice]] - options in a multiple choice question

### Display Directives

A display directive defines something that will be directly displayed to the student.

- [[!img and !video|media]] - insert images or video
- [[!link|link]] - insert a link.  There is an alternative syntax for inline links.  See [[this page|link]] for details.
- !brk - insert a link break.  This is equivalent to a `<br>` HTML tag
- [[!code|code]] - insert block code.  There is an alternative syntax for inline code.  See [[this page|code]] for details.
- [[horizontal line|Horizontal Lines]] - Using 3 or more hyphens, asterisks, or underscores will render a horizontal line. See [[this page|Horizontal Lines]] for more details.
- [[tables|Tables]] - See [[this page|Tables]] for details on rendering tables.

## Formatting

Klein uses a Markdown-like syntax formatting.  Currently, the following formatting rules are implemented:

- Use `*` single asterisks for *italic*
- Use `**` double asterisks for **bold**
- use `***` triple asterisks for ***bold italic***
- Define headers using number signs.  `#` is equivalent to `<h1>` in HTML, `##` = `<h2>` etc until `####`.

### Formatting inline equations

At times you may want to write an equation that updates on page load, using variables.  This is achieved via a special escape sequence.  See [[This page|variables]] for details.
