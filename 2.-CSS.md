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