# Overview

Authoring new content using Klein's authoring language is currently a mix between Markdown and some specific directives that are unique to Klein.

There are two major concepts to understand: Text, directives, and environments.  Text is simply the content that you want to provide to the students.  Directives form the core of the authoring language.  These instruct the parsing scripts on how to modify text for enhanced display or enhanced functionality.  Environments are special directives that can themselves contain other directives, and being within a particular environment affects the display properties of the text and directives within that environment.

## List of Directives

Note: This list is incomplete

- [[!Book|Book]] - Environment directive.  The !Book environment holds the contents that are seen by students.
- !endBook - defines the end of a Book environment.  See [[!Book|Book]] for more details.
- [[!Page|Page]] - Environment directive.  The !Page environment holds the contents of a single page in a book.  All content that students see must be within a !Page, and that page must be within a !Book.  
- !endPage - defines the end of a Page environment.  See [[!Page|Page]] for more details.