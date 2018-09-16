This chapter covers:
* Deriving new output from data with computed properties
* Adding event bindings to the DOM
* Observing data during the update portion of the Vue lifecycle
* Responding to user interaction
* Conditionally rendering markup

To add an array within the store (data piece of Vue constructor) use `[]`

### Event Binding
You can bind an element to any standard DOM event-- click, mouseup, keyup and so on by using an event binding.

Use the `v-on` directive to bind a snippet of Javascript, or a function to a DOM element. The code or function will execute when the DOM event is triggered.

![](https://github.com/BrianMKauf/VueInAction/blob/master/Images/Event_Binding_Syntax.png)

##### You can replace `v-on` with `@` if desired

### Computed Property
Can be bound to the DOM just like any other property defined by our instance, but they typically provide functionality to derive new information from the current state of an application.

Think of the properties in the data object as representing data we store in the database, and computed properties as dynamic values that are used primarily within the context of our view. (Just a rule of thumb)

For example, take a persons first or last name. This is commonly stored in a database. However, it would be redundant and error prone to store their full name. If we wanted to display their name a computed property would a great way to do it!

Computed properties are typically calculated using instance data, their return value will be updated automatically when the underlying data changes.

![](https://github.com/BrianMKauf/VueInAction/blob/master/Images/Computed_Property_Data_Flow.png)

### v-show

Sets the elements display property to none if the result is false. This hides the element and its contents from view. It is still present within the DOM. When the expression is true, the inline style is removed.

Try to wrap multiple elements within a div and use v-show once, versus using v-show multiple times if possible.

### v-if and v-else

![](https://github.com/BrianMKauf/VueInAction/blob/master/Images/V_If_Directive.png)

The `v-else` must be placed directly after the other `v-if` element.

Similar to the v-show, you want v-if & v-else to be attached to a single element.


### v-show vs v-if/v-else

* `v-show` directive hides or shows an element using CSS
* `v-if/v-else` directive removes the content from the DOM completely”

Use v-show when:
* There is no else case

Use v-if/else when:
* This or that


### Computed properties vs methods

“Computed properties are useful when you’re trying to derive a value of some sort. The value will be automatically updated whenever any of its underlying values are updated. It’s also cached so to avoid repetitively calculating a value that doesn’t need to be recalculated when it hasn’t changed, like in a loop. On the other hand, methods are just functions bound to the Vue instance. They only evaluate when they are explicitly called. Unlike computed properties, methods accept parameters. Computed properties cannot accept parameters. Methods are useful in the same situations any JavaScript functions would be useful.

## Javascript ES6(ES2015) Notes
### ternary operation

Shortcut for the if statement. i.e. `this.showProduct ? false : true;`

### method

The `function()` declaration is optional:

* ` addToCart: function () {
                this.cart.push(this.product.id);
            }`
* ` addToCart() {
                this.cart.push(this.product.id);
            }`



