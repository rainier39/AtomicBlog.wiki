# Introduction
Blog posts and your blog's footer are formatted using my own implementation of Markdown. This is accomplished with regular expressions, and can be seen in the `core/formatter.php` file. I have created this documentation page to spare users from having to look at that, however. There are also post formatting buttons within the software, though they only contain most, not all of the Markdown that the software supports.

Note that because I used regular expressions and not a proper Markdown parser, this is a non-standard implementation of Markdown. I may not have implemented the full range of formatting for each Markdown element. In addition, I have implemented some non-standard, extended Markdown.
## Standard Markdown
### List
Using asterisks or dashes followed by a space. Like so:
```
- Item
- Item
* Item
* Item
```
### Numeric list
Using a number followed by a dot or a closing parenthesis. Like so:
```
1. Item
2. Item
1) Item
2) Item
```
### Bold
Using two asterisks on each side. Like so:
```
**Bold**
```
### Italic
Using one asterisk on each side. Like so:
```
*Italic*
```
### Code block
Using 3 backticks (`) on each side.
### Inline code
Using one backtick on each side. Like so:
```
`Code`
```
### Heading
A hash followed by a space. Like so:
```
# Heading
```
### Subheading
Two hashes followed by a space. Like so:
```
## Subheading
```
### Horizontal rule
Three dashes. Like so:
```
---
```
### Blockquote
A greater than symbol followed by a space. Like so:
```
> Blockquote
```
### Image
Exclamation mark, alt text (optional) in square brackets, image link in parentheses. Like so:
```
![alt text](https://example.com/image.png)
```
### Link
Link text in square brackets, URL in parentheses. Like so:
```
[link text](https://example.com)
```
OR
Shorthand form, link in angle brackets. Like so:
```
<https://example.com>
```
### Reference-style links
See below:
```
[thing to reference][1]
OR
[link text](#ref_2)
...
[1]: https://example.com
OR
[2]: https://example.com (Link text)
OR
[3]: https://example.com "Link text"
OR
[4]: https://example.com 'Link text'
```
### Paragraph
Two newlines. Like so:
```


```
### Linebreak
Two spaces. Like so:
```
Text  
```
## Extended Markdown
### Strikethrough
Two tildes on each side. Like so:
```
~~Text~~
```
### Highlight
Two equals signs on each side. Like so:
```
==Text==
```