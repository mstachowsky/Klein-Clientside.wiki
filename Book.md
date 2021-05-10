# The !Book Directive

**Syntax**: `!Book bookName`

**Ending Tag:** `!endBook`

The text string "bookName" may contain spaces and special characters.  It is displayed at the top of a Book.

## Description

The !Book directive is used to contain pages, which contain content.  All pages must be within a !Book environment.  Books are ended with an !endBook directive.  The !Book directive exists so that other environments may be defined outside of the Book, for example variables for random question generation.