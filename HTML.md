# HTML and basic CSS

**HTML** describes the structure of a webpage. HTML code is made up of **HTML Elements**, which are usually made up of an opening and a closing **tag** (usually) and tell the browser information about the content within those tags. HTML elements can also contain **attributes**, which provide even more information about the content of an element. An attribute contains a name and a value.

## Structure

`<!DOCTYPE html>` : Tells the browser which version of HTML to use.  
`<html></html>` : All HTML content needs to be placed within these tags.  
`<head></head>` : Contents of this element contain information about the page, rather than content to be displayed.  
`<title></title>` : Contents of this element are shown in the window browser "tab" or at the top of the window.  
`<body></body>` : Everything nested within these tags will display in the main browser window.  

Here is how a document will look with basic HTML structure in place:

```
<!DOCTYPE html>
<html>
  <head>
    <title></title>
  </head>
  <body>
  </body>
</html>
```

## Block Elements (Element will display on a new line)

`<h1></h1>` – `<h6></h6>` : HTML has 6 heading levels. `<h1>` tags are used for main headings, `<h2>` for subheadings, and so on.  
`<p></p>` : Surrounds paragraphs of text.  
`<ol></ol>` : Ordered list. It will display as a numbered list. Contents of the list use the `<li>` elements and browsers indent lists by default.  
`<ul></ul>` : Unordered list. It will display as a bulleted list. Contents of the list use the `<li>` elements and browsers indent lists by default.  
`<li></li>` : List item. Each item on the list needs to be contained within the opening and closing tags.  

## Inline Elements (Element will continue on the same line as neighboring elements)

`<strong></strong>` : Strong tag. Text within the opening and closing tag will be rendered in bold.  
`<em></em>` : Emphasis tag. Text within the opening and closing tag will be rendered in italics.  
`<a></a>` : Anchor tag (link tag). Users can click on anything between the opening and closing tags. You specify what page to link to using the href attribute. Example: `<a href="about-us/departments.html">Check out our departments</a>`  
* **Absolute URL(https://…)**  : use to link to a completely different website.
* **Relative URL (departments.html)** : use to link to another page within the same site. Need to list any folders that the page is nested within. The path is relative to where the current HTML file is.
* **target attribute** : use the `target="_blank"` attribute to open a link in a new window. Example `<a href="https://www.wikipedia.com" target="_blank">Go to Wikipedia</a>`

`<img>` : Image tag. It has no closing tag. Element must contain a src attribute and an alt attribute. Example: `<img src="images/logo.gif" alt="The company logo.">`  
 * **src attribute** : Source attribute tells the browser where to find the image. Can be a relative or absolute URL.  
 * **alt attribute** : Alternative attribute provides a description of the image for people using screen readers and search engines.  

## Grouping Elements

`<div></div>` : Allows you to group elements into a block. Contents of a div will start on a new line. Helps organize your code into sections.  
`<span></span>` : Acts like the inline version of the `<div>`  element. Most often used to differentiate text for CSS styling.  

## Identifying Attributes

* **id attribute** : Used to uniquely identify any element as different from other elements. No two id attributes can have the same value. Can be used to style the page with CSS or manipulate the page with JavaScript. Example: `<div id="header">`
* **class attribute** : Used to identify several elements within a document as different from other elements. You can have multiple class attributes on one element and multiple elements with the same class. Example: `<span class="important">`

