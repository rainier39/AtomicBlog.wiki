AtomicBlog uses a custom template engine (see `core/template.php`). For those who don't know, templates are simply a way to separate HTML (frontend) from the server-side logic (backend). In essence, there are a bunch of HTML files in the `templates` directory. They are named according to which page they're for. The files contain various placeholders, where the template engine inserts content as dictated by the server-side PHP scripts.

The template engine also supports conditionals (if statements), though they are currently crude as they are implemented using regular expressions. I will eventually change them, but for now they can't be nested.

# How it works
The `render_template()` function takes the filename of the template file in the templates directory (e.g. `mypage.html`), which can also be blank to do nothing. This is done on 404 pages in the software. The second argument to the function should be a keyed array, containing all of the data you wish to pass to the template engine. Finally, there is an argument for whether or not to echo the rendered template to the page or just return it as a string.

The `render_page()` function is a wrapper for the previous function, the main difference is it includes the header and footer pages, and accepts a title argument for the page title.

How it works is pretty simple, as illustrated below:
```php
// The PHP code.
$args = array (
 "content" => $mycontent,
 "footer" => $showfooter ? "footer content" : ""
);
render_template("example.html", $args);
```
```html
<!-- The template file. -->
<div>
 <h1>blah blah</h1>
 {{{ content }}}
 {% if (footer) %}
 <hr>
 {{{{ footer }}}}
 {% endif %}
</div>
```

As one can see, the names in the array correspond to the names of the "placeholders" in the template file. See the syntax guide below for more details.

# Template syntax
## Comments
HTML comments may be included in template files, and they are omitted by the template engine so they aren't outputted to the page. Like so:

```html
<!-- my comment -->
```

## Conditionals
The conditional statements appear as below. If the condition evaluates to true, the template engine includes the text until the endif block is reached. The condition's true/false values are not only the binary true/false, but also something like the empty string would be false, and so forth.

```html
{% if (CONDITION) %}
things that only show up if the condition evaluates to true
{% endif %}
```

## Formatted text
Four curly braces means the content will be outputted as formatted by AtomicBlog's Markdown formatter. This is used on the footer template, for instance. Unless there is a flaw in the formatter, it is safe to include user-supplied values as they will be escaped and not lead to XSS.
```html
{{{{ content }}}}
```

## Escaped text
Three curly braces means the content will simply be escaped with `htmlspecialchars()`, meaning it's safe to include user-supplied values, and it won't lead to XSS.
```html
{{{ untrustedcontent }}}
```

## Raw text/HTML
Two curly braces means the content will simply be echoed to the page. This is dangerous if user-supplied values are used and not escaped by the programmer. However, this is necessary if you wish to output additional HTML to the page.
```html
{{ trustedcontent }}
```

## Language strings
Two square brackets are used to include language strings. The language string name itself is included as seen below. Additionally, some language strings take arguments. Those can be supplied here, they should be included in your array. Like so:
```php
$args = array(
 "author" => $author
);
```
```html
[[ global.users ]]
OR
[[ global.by,author ]]
```

## URLs
Three square brackets can be used to supply the content to the `makeURL()` function. Basically, you can create a hyperlink to some page. Like so:
```php
$args = array(
 "mylink" => "panel/newpage"
);
```
```html
[[[ mylink ]]]
```