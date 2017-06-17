# quick-template js library
## Functions

**`setPlaceholderSymbol(left, right)`**

sets left and right symbol used for placeholders in template
default: <nowiki>[[something]]</nowiki>
if you need for exapmle ${something}, use:
setPlaceholderSymbol('${', '}')

**`setAttributePrefix(prefix)`**

sets prefix in template, that will be removed after processing
default prefix is 'data-tmpl-'
example:
'data-tmpl-style="color:red"' after processing gets 'style="color:red"'
Why use it?
Because code editors show warnings if you put in style code with placeholders,
for example 'style="color:[[color]]"'

**`process(template, model)`**

process the template, puts fields from model into placeholders

**`randomInt(min, max)`**

return random integer from given range

**`randomFloat(min, max)`**

return random float from given range

**`randomByMask(mask)`**

return random string for given mask, puts digit instead of '_',
for exapmle if mask is '____-____' it may return '2132-9239'

**`randomStr(buffer, size)`**

return random substring with given size, for buffer