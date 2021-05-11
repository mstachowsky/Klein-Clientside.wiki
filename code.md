# Formatting code

In Klein, code is formatted differently than regular text in order to distinguish it.  The font is changed to Courier New, and the text has a light grey background applied to it. There are two ways to put code into a page: full lines of code and inline code.

## Full Lines of Code

If you want an entire line to be formatted as code, putting `!code` at the beginning of a line of text will render that text in courier new font with a grey background, to distinguish code from regular text

## Inline Code

Three backticks (\`\`\`) at the start and end of a string will enclose inline code.  This puts the code directly into the line.  This can be used instead of the !code directive if you wish, and is much more helpful for writing code in other lines of text.  For instance, if you want to call attention to a function name, you would use inline code:

` This is an example using inline \`\`\`code\`\`\` `

This would render as:

This is an example using inline `code`.