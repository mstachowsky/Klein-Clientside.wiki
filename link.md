# Creating Links

There are two ways to create a link.  Most often you will likely use inline links, but it is possible to create a link via a !link directive as well.

## Inline links

Inline links are enclosed with three square brackets `[[[` and end with three closing square brackets `]]]`.  An inline link is broken into two components: the address and the text.  The two components are separated by three colons: `:::`.  An inline link therefore looks like this: `This is text [[[https://ww.google.ca:::this is a link to google]]] and this is more text`.

## The `!link` directive

A link directive creates a block level link.  See below ("Markdown Syntax") for how to create an inline link.  A link is added using the `!link` directive.  Links always open in a new, blank tab. The syntax is:

`!link address inner text as a string with separated values ID`

The address should be a full web address (https:////www. etc).  The inner text is the hyperlink text itself.  It can be any text that is valid HTML.  The last entry must be the ID, separated from the rest by spaces.  An example:

`!link https://www.google.ca This is a link to google googleOID`

This will render as the html:

`<a href = https://www.google.ca target="_blank" id="googleOID">This is a link to google <\a>`
# JSON Update Branch
## Inline Links
Inline links can be used using the following syntax: `[Link Text](Link)`

Example: `This is an inline link [I'm an inline-style link](https://www.google.com) that was an inline link` would render as 

This is an inline link [I'm an inline-style link](https://www.google.com) that was an inline link

