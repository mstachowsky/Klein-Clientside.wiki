# Lists

There are two types of list in Klein: an unordered list and an ordered list.

## The !list directive

**Syntax**: `!list` appears on one line, then on subsequent lines are individual `!item` directives (see below) 

**End tag**: `!endList`

This produces an unordered, bullet-point list.

## The !oList directive

**Syntax**: `!oList` appears on one line, then on subsequent lines are individual `!item` directives (see below)

**End tag**: `!endList`

This produces an ordered list with numeric order.

## The !item directive

An `!item` is a list item.  Items may extend on multiple lines, and may contain MathJax and Markdown syntax formatting.  It is not currently possible to display images or videos in list items.

## Nesting lists

It is possible to nest lists.  In order to do this, simply start a new list inside of a list environment.  This new list must be ended using !endList.  See below for an examples

## Examples

Here is an example of the syntax to make an unordered list:

```
!list
     !item This is the first item.  
     !item This has Mathjax in it $y = x^2$
     !item  This is a

            multi-line item
     !item This is the next item after that one.  It includes **bold** text
!endList
```

Here is an example of the syntax to nest lists.  In this example I nest an ordered list inside of an unordered one:

```
!list
     !item This is the first item
     !oList
           !item This is the first item in the nested list
           !item This is the second item
     !endList
     !item This item follows the last list
!endList
```