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

## CSS - Cascading Style Sheets

With CSS, you can create rules to control the way that each HTML element – and its contents – is displayed in the browser. Imagine that there is an invisible box around every HTML element on your page. You could have CSS rules to change the width, height, border (color, width and style), background color, and position of the box. You could also have CSS rules to change the font, size, color, style, etc of the text contained within the box.  

CSS rules should go in a separate folder called css and in a file called _styles.css_ and it is linked to your HTML file with the `<link href="css/styles.css" type="text/css" rel="stylesheet" />` nested in the `<head>` section.  

Each CSS rule must contain two parts: a **selector** and a **declaration**. A declaration is made up of **properties** and **values**. Here is an example of a CSS rule:  

```
p { 
  font-family: Arial;
}
```

The `p` selector tells the browser that this rule should apply to all `<p>` elements. The property `font-family` indicates the aspect of the element you want to change. The value `Arial` specifies the setting for the chosen property.  

Checkout _https://developer.mozilla.org/en-US/docs/Web/CSS/Reference_ for an exhaustive list of css properties and values.

## CSS Selectors

`* {} `: Universal selector. Targets all elements on the page.  
`h1, h2, h3 {}` : Type selector. Matches all element names.  
`.important {}` : Class selector. Matches any element with the class listed after the period.  
`#header {}` : Id selector. Matches the element with the id listed after the `#`.  
`h1 p {}` : Descendant selector. Matches any element that is a descendant of another element.  
In this case, it would target any `<p>` elements inside of any `<h1>` elements.  

If two or more rules apply to the same element, the latter rule will take precedence. Also, the more specific rule will take precedence. 

## Color

You can use either an **RGB value**, **hex code**, or a **color name** to set colors in CSS. Use the `color` property to set text color and the `background-color` property to set the background color in a given element.  Examples:

```
RGB value : color: rgb(100, 100, 90);
Hex code : color: #ee3e80;
Color name : color: DarkCyan;
```

## Box Model

Think of each element as a box. You can use the `margin`, `border`, `padding` and `background color` properties to manipulate the appearance of the box.

![Box Model Image](http://images.learnhowtoprogram.com/box-model.png)


## Float

Use the `float` property to make elements float to the left or right side of the page. Other elements will wrap around the floated element.

## Bootstrap

Bootstrap is a huge library of classes that you can add to your website to make it look nice without having to spend a lot of time fiddling with the CSS. It is very helpful for programmers who want to focus more on the back-end rather than the front-end of their site. Bootstrap can be downloaded [here](http://getbootstrap.com/) and the _bootstrap.css_ file can be save in your _css_ folder. To use Bootstrap in your project add `<link href="css/bootstrap.css" rel="stylesheet" type="text/css">` _above_ the link to your own _styles.css_ file. 