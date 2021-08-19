# Development Plan

Note: Everything that is completed will be crossed out but not deleted to keep track of progress

## The road to V1.0

Klein is currently at version 0.9 and is feature-complete for V1.0.  However, there is some eccentricity that needs to be fixed before we are ready to release 1.0.  Specifically:

### MathJax
- MathJax does not render entirely correctly.  Users should expect to use MathJax using its full range of capabilities.  Specific issues around ~multi-line equations~, especially the cases environment, need to be addressed.

- MathJax needs to be hosted locally so that we don't break Klein if MathJax updates

### Authoring
- ~Klein's markup language doesn't make much sense for users of Markdown, and there is really no reason for us to have custom tags for things like code and inline links.  Markdown should be fully supported~.

- It should be possible to group pages into sections

- ~It should be possible to make block code.  Markdown syntax is just fine for this and once implemented it's very likely the !code directive will no longer be needed.  That directive will be kept in for legacy reasons~

- Height/width should be optional for images and videos

### Under-the-hood
- ~!item directive should enter a new environment, rather than a one-line directive.  Things like videos or images, even answer boxes, should be allowed inside of them.  We should also simplify the process of making a list item to use Markdown syntax (just a - at the beginning of a line) when a one-line item is all that's needed~.

- Raw string display - it should be possible to display a string exactly as written.   Some form of string environment is required.

- Books with no pages should be allowed - this is a minor fix to the JSON parser that will make setup of book templates easier.

- Responsive pages - This is probably the biggest thing.  Klein displays very poorly on mobile, if you have long page titles they get cut off, and generally speaking the formatting is poor when tested on multiple screen sizes.

- createNewBook.py needs to be fixed so that it works on both Windows and Linux

## The road to V1.1

V1.1 will be all about getting an authoring environment set up so that we don't need to code in Markdown anymore.  ~This will focus around getting an editor up and running in some useful way.  Ideally this will be a web-based editor based on what is already written~.