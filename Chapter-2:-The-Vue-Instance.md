### This chapter covers:
* Creating a Vue instance
* Observing the Vue lifecycle
* Adding data to a Vue instance
* Binding data to markup
* Formatting our output

At the heart of every Vue application is the root Vue instance (often just called the Vue instance). You create a Vue instance by invoking the root constructor, `new Vue()`. This constructor accepts a single JavaScript object, known as the options object. 

`new Vue({ /* options stuffs */ })`

The first option we will learn about is the `el` option. The el option specifies a DOM element where Vue will mount the application.

## Our First Vue App!

To display text within an element, use: `<xxx v-text="string to display"></xxx>`. You can also use interpolation(mustache syntax) `{{xxx}}` to bind to a property.

### Vue Lifecycle

![](https://github.com/BrianMKauf/VueInAction/blob/master/Images/Vue%20Lifecycle.png)

#### Lifecycle hooks

A hook is just a function that gets "hooked" onto some part of the Vue library's code. Whenever Vue reaches that part of the code during execution, it calls the function you define or continues along if there's nothing to do.


### v-text
`v-text=`  
Updates the element’s textContent. If you need to update the part of textContent, you should use {{ Mustache }} interpolations.

### v-bind
`v-bind:Src`

Use this because the element attribute cannot be bound using simple text interpolations. Any valid element attribute can be bound using the v-bind directive. There are special cases for styles, classnames, and some other scenarios

### v-html
 
HTML directive, outputs as html, not text
Only use when the value is one you can trust

### Mustache interpolations

{{ text-goes-here }}

### Functions within filters
You can filter data, to format it(such as a $ amount). Put the filter function within `filters` of the Vue constructor, then you can pipe the data into the filter, such as {{product.price | formatPrice}}

To view objects within the data store in the console of the browser, you can find the objects in `webstore`
