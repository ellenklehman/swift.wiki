In JavaScript, arrays allow us to use more than one piece of information at a time. Essentially an array is a list of things grouped together. In JavaScript, an array looks like:

```
var months = ["january", "february", "march", "april", "may", "june", "july", "august", "september", "november", "december"];
```

Arrays can include variables, strings, numbers, booleans in any combination. You can also nest one array inside of another array.

Arrays have methods, just like numbers and strings. Here are a few examples:

```
var fruits = ["apple", "orange", "passion fruit", "kiwi"];
>fruits.pop();
>"kiwi"
> fruits;
["apple", "orange", "passion fruit"]

> var numbers = [1, 2, 3];
> numbers.reverse();
[3,2,1]
> numbers;
[3,2,1]
```

Some of the most helpful methods are the `push()` method, which adds an element to an array; the `concat()` method, which returns a new array that is a combination of the two arrays it was called on; and the `join()` method, which will join the elements in the array and return them as a string.

To access an element from an array, we use **bracket notation**.

```
> var letters = ['e', 'p', 'i', 'c', 'o', 'd', 'u', 's'];
> letters[0]
"e"
> letters[4]
"o"
```

It is conventional for the variable of an array to be plural, making it clear that the variable refers to a collection of things.

What if we want to loop through the array and alert the user with each element in the array? Well the easiest would be to use a `forEach()` loop. 

```
letters.forEach(function(letter) {
  alert(letter);
});
```

When we don't have an array to work with but we know generally how many times we want the loop to run, we can use a `for` loop. Here is what it looks like:

```
for(i=0; i<=letters.length; i++) {
  alert(letters[i]);
};
```
We will be using a loop to print out our checkbox values to the screen after a user has submitted the form.

Now let's get back to our project. We have a button that the user can click to access an order form to order some baked goods. Let's make that form functional.

We haven't yet added a submit button to our form in the JavaScript click callback, so let's do that now right before the last `</form>` element in the js file.

```
  '<button type="submit" id="order-btn" class="btn">Place order!</button>' +
```

Now in our _scripts.js_ file we need to create a `submit()` function on the form.

```
  $("form.order-form").submit(function(event){
    var name = $("input#name").val();
    var email = $("input#email").val();
    var pastries = [];
    $("input:checkbox[name=pastry]:checked").each(function(){
      var individualPastry = $(this).val();
      pastries.push(individualPastry);
    });
    event.preventDefault();
  });
```

In that submit function, we will be gathering the input from the users in the same way that we did with the comment form - by using the `val()` jQuery method. The line  `$("input:checkbox[name=pastry]:checked").each()` tells jQuery to look at all of the form's inputs that have the type `checkbox` with the name `pastry` and then only to select the ones that are `checked`. Since there are many of them on the form, we need to look at each of them with the `each()` method. Then inside of that callback function, we can grab the value of each individual box and push it to an empty array. The array needs to be declared _outside_ of the `each()` method so that it will save the values, even after the `each()` method is done running.

Now let's create a receipt for the user to show that we have captured what they ordered.

In our _index.html_ file, we will create a "receipt" that we will hide until they submit their order, and then we will show it. 

```
<div id="receipt">
  <h3>Your Order Details</h3>
  <h5>Thank you for purchasing from A Time for Sweets!</h5>
  <p>Name:<span class="receipt-name"></span></p>
  <p>Email:<span class="receipt-email"></span></p>
  <ul class="receipt-pastries">
  </ul>
  <h6>Your order will be delivered soon!</h6>
</div>
```

In our _styles.css_ file, we will hide this "receipt":

```
#receipt {
  display: none;
}
```

So now we can update our submit function in our _scripts.js_ file to add in the correct information from the order form.

```
      $("form.order-form").submit(function(event){
        var name = $("input#name").val();
        var email = $("input#email").val();
        var pastries = [];
        $("input:checkbox[name=pastry]:checked").each(function(){
          var individualPastry = $(this).val();
          pastries.push(individualPastry);
        });
        $(".receipt-name").append(name);
        $(".receipt-email").append(email);
        pastries.forEach(function(pastry) {
          $(".receipt-pastries").append("<li>"+ pastry + "</li>");
        });
        $("#receipt").show();

        event.preventDefault();
      });
```

Let's try it out. Oops, something is wrong. What is happening on the page? Well because our JS loads when the page loads, the submit function isn't attached to the button on the form. We need to place this entire function inside of the previous click function to enable it to work.