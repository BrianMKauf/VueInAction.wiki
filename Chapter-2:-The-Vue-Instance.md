### This chapter covers:
* Creating a Vue instance
* Observing the Vue lifecycle
* Adding data to a Vue instance
* Binding data to markup
* Formatting our output

At the heart of every Vue application is the root Vue instance (often just called the Vue instance). You create a Vue instance by invoking the root constructor, `new Vue()`. This constructor accepts a single JavaScript object, known as the options object. (i.e. `new Vue({ /* options stuffs */ })`)

The first option we will learn about is the `el` option. The el option specifies a DOM element where Vue will mount the application.

## Our First Vue App!

To display text within an element, use: `<xxx v-text="string to display"></xxx>`. You can also use interpolation(mustache syntax) `{{xxx}}` to bind to a property.