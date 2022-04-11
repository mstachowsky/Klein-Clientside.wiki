# The !img and !video directives

These two directives must be on their own line.  The syntax is:

`!img imgSrc.extension width height id`

or

`!video videoSrc.extension width height id`

`imgSrc.extension` is the image source (similar for `videoSrc.extension`).  It is identical to what is used in HTML and can include a directory path.  It is not given in quotes.

`width` and `height` are width and height in pixels.  Height is required at the moment for legacy reasons, but will be made optional in the future.  

Update: the parameters width and height are now omitted from the markdown syntax.

`id` is an ID string.  It must be present at the moment but again will be made optional in the future.

# Markdown Update
## Inline Images
The syntax for inline images would look like this: `![alt text](Image Location)`

In use this line `![logo](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png)` would render like this:

In use this line

![logo](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png)

would render like this:
## Inline Videos
The syntax for inline videos would look like this: `[![alt text](Video Thumbnail)](Video Location)`