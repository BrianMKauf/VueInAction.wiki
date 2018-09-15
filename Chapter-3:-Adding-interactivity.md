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


