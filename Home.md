# quick-template js library
## Functions

**setPlaceholderSymbol(left, right)**
sets left and right symbol used for placeholders in template
default: '[[something]]'
if you need for exapmle ${something}, use:
setPlaceholderSymbol('${', '}')

**setAttributePrefix(prefix)**
sets prefix in template, that will be removed after processing
default prefix is 'data-tmpl-'
example:
'data-tmpl-style="color:red"' after processing gets 'style="color:red"'
Why use it?
Because code editors show warnings if you put in style code with placeholders,
for example 'style="color:[[color]]"'