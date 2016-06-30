**jQuery** is a JavaScript library used to make web pages interactive. With jQuery we can select elements on a page and manipulate them. We need to download it from [https://jquery.com/](https://jquery.com/)  and add it to our _js_ folder. We use the `jQuery()` function to access particular parts of our HTML file. Then we can use any jQuery **event handler** functions to "listen" to HTML elements and respond when the event happens.

Event handlers need to be added after the HTML loads, so we use `jQuery(document).ready(function() {});` to wrap around all of our jQuery functions in our _scripts.js_ file. Let's add a `<script>` tag to our _index.html_ document so our page knows where to look for the JS scripts.

```
<script src="js/jquery-3.0.0.js"></script>
```

Let's add some code so that our page will alert the user when they click on various HTML elements:

```
jQuery("h1").click(function() {
  alert("This is an 'h1' header.")
});
```

In this example, we pass in an **anonymous callback function** into the `click()` event handler. It is not executed immediately, but rather executes when the `<h1>` element is clicked. 

Often we will see the `jQuery()` function shortened to `$()`. So the code we have written so far would look like this:

```
$(document).ready(function() {
  $("h1").click(function() {
    alert("This is a header.");
  });

  $("p").click(function() {
    alert("This is a paragraph.");
  });

  $("img").click(function() {
    alert("This is an image.");
  });
});
```

Now let's learn how to show and hide HTML elements with jQuery. Let's say that we want our users to be able to click on the image on the web page and have a description of the image appear. We can add in a description in a `<div>` element with the id `image-description` to our _index.html_ file below the image tag.

```
<div id="image-description">
  <p>This is our baker kneeding the dough for our delicious Washington's Cherry Pie. Our
  bakers are always hard at work to provide you with the best treats that money can buy.</p>
</div>
```

We want this description section to be hidden when the user first loads the page, so we will use the `display` property in CSS to hide this `<div>`.

```
#image-description {
  display: none;
}
```

Now we need to select the `<img>` HTML element with jQuery and then attach a `.click()` function onto it. 

```
$("img").click(function() {
  $("#image-description").show();
});
```

Inside the `{}` of the function, we tell the computer what to do when the image is clicked - or in other words, show the new `div`, by selecting the id we placed in it with jQuery and then using the `.show()` function. jQuery also has a `.hide()` function that works the opposite way.

If we wanted to have the description section toggle between showing and hidden, we could use the `.toggle()` function instead of the `.show()`.

Another neat thing that we can do with simple jQuery is adding and removing classes, which will make it so we can add new styling to a page with just a click of a button.

Let's add a button into our _index.html_ page that says "change background". `<button class="change-background" id="green">Change background</button>`. Now we can add some JS to our _scripts.js_ file.

```
$("button#green").click(function() {
  $("body").addClass("green-background");
});
```

We have used the `.addClass()` function to add a class - `green-background` - to the `<body>` element. And then in our _styles.css_ file, we can add a new class called `green-background` that will change the background color to green.

```
#green {
  background-color: #00e6ac;
}
```

We could then add another button that removes the class. `<button class="change-background" id="none">Remove background</button>`. Now some new JS with the `.removeClass()` function:

```
$("button#none").click(function() {
  $("body").removeClass("green-background");
});
```

`removeClass()` without an argument removes all classes from the selected element; if you'd like to just remove a specific class, you can pass it in as an argument (or pass in multiple classes separated by spaces).