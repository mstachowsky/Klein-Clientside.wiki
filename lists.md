# Lists

There are two types of list in Klein: an unordered list and an ordered list.

## The !list directive

**Syntax**: `!list` appears on one line, then on subsequent lines are individual `!item` directives (see below) 

**End tag**: `!endList`

This produce an unordered, bullet-point list.

## The !oList directive

**Syntax**: `!oList` appears on one line, then on subsequent lines are individual `!item` directives (see below)

**End tag**: `!endList`

## The !item directive

An `!item` is a list item.  Items may extend on multiple lines, and may contain MathJax and Markdown syntax formatting.  It is not currently possible to display images or videos in list items.

## Example

Here is an example of the syntax to make a list:

```
!list
     !item This is the first item.  
     !item This has Mathjax in it $y = x^2$
     !item  This is a

            multi-line item
     !item This is the next item after that one.  It includes **bold** text
!endList
```