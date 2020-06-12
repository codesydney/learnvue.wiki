## 1. The Vue Instance
### What have we learned?
* How to begin writing a Vue application with a Vue instance, and how to load basic data onto the webpage.
* The Vue instance is the root of every Vue application
* The Vue instance plugs into an element in the DOM
* The Vue instance’s data can be displayed using the mustache-like syntax {{ }} called an expression.
* Vue is reactive
### Challenge
Add a description key to our existing data object with the value “A pair of warm, fuzzy socks”. Then display description using an expression in an p element, underneath the h1.
![1-the-vue-instance](https://user-images.githubusercontent.com/7553347/84029649-16de8a00-a9d6-11ea-8c12-6f7f68c2f9f3.PNG)

## 2. Attribute Binding
### What have we learned?
* Data can be bound to HTML attributes.
* Syntax is v-bind: or : for short.
* The attribute name that comes after the : specifies the attribute we’re binding data to.
* Inside the attribute’s quotes, we reference the data we’re binding to.
### Challenge
Add a link to your data object, and use v-bind to sync it up with an anchor tag in your HTML. Hint: you’ll be binding to the href attribute. NOTE: Because it’s so common, there’s a shorthand for v-bind, and it’s just a colon :
![2-attribute-binding](https://user-images.githubusercontent.com/7553347/84030484-7a1cec00-a9d7-11ea-90a3-1af50dff5d0b.PNG)

## 3. Conditional Rendering
### What have we learned?
* There are Vue directives to conditionally render elements:
> * v-if
> * v-else-if
> * v-else
> * v-show
* If whatever is inside the directive’s quotes is truthy, the element will display.
* You can use expressions inside the directive’s quotes.
* V-show only toggles visibility, it does not insert or remove the element from the DOM.
### Challenge
Add an onSale property to the product’s data that is used to conditionally render a span that says “On Sale!”
![3-conditional-rendering](https://user-images.githubusercontent.com/7553347/84031479-172c5480-a9d9-11ea-878c-9f1f43f6e90b.PNG)

## 4. List Rendering
### What have we learned?
* The v-for directive allows us to iterate over an array to display data.
* We use an alias for the element in the array being iterated on, and specify the name of the array we are looping through. > Ex: v-for="item in items"
* We can loop over an array of objects and use dot notation to display values from the objects.
* When using v-for it is recommended to give each rendered element its own unique key.
### Challenge
Add an array of sizes to the data and use v-for to display them in a list.
![4-list-rendering](https://user-images.githubusercontent.com/7553347/84033006-902cab80-a9db-11ea-9d3c-a91502fb21eb.PNG)

## 5. Event Handling
### What have we learned?
* The v-on directive is used to allow elements to listen for events
* The shorthand for v-on is @
* You can specify the type of event to listen for:
> * click
> * mouseover
> * any other DOM event
* The v-on directive can trigger a method
* Triggered methods can take in arguments
* this refers to the current Vue instance’s data as well as other methods declared inside the instance
### Challenge
Create a new button and method to decrement the value of cart.NOTE: Because it’s so common, there’s a shorthand for v-on, and it’s just an @ sign
![5-event-handling](https://user-images.githubusercontent.com/7553347/84034589-e0a50880-a9dd-11ea-9822-f5b35d2a5898.PNG)

## 6. Class & Style Binding
### What have we learned?
* Data can be bound to an element’s style attribute
* Data can be bound to an element’s class
* We can use expressions inside an element’s class binding to evaluate whether a class should appear or not
### Challenge
When inStock is false, bind a class to the “Out of Stock” p tag that adds text-decoration: line-through to that element.
![6-class-and-stylebinding](https://user-images.githubusercontent.com/7553347/84135907-e22e0980-aa8d-11ea-9866-98b3fdf6a5e6.PNG)

## 7. Computed Properties
### What have we learned?
* Computed properties calculate a value rather than store a value.
* Computed properties can use data from your app to calculate its values.
### Challenge
Add a new boolean data property onSale and create a computed property that takes brand, product and onSale and prints out a string whenever onSale is true.
![7-computed-properties](https://user-images.githubusercontent.com/7553347/84139306-f88a9400-aa92-11ea-93e2-aee12e009fc2.PNG)

## 8. Components
### What have we learned?
* Components are blocks of code, grouped together within a custom element
* Components make applications more manageable by breaking up the whole into reusuable parts that have their own structure and behavior
* Data on a component must be a function
* Props are used to pass data from parent to child
* We can specify requirements for the props a component is receiving
* Props are fed into a component through a custom attribute
* Props can be dynamically bound to the parent’s data
* Vue dev tools provide helpful insight about your components
### Challenge
Create a new component for product-details with a prop of details.
![8-components](https://user-images.githubusercontent.com/7553347/84143626-3dfe8f80-aa9a-11ea-8ffb-723109a62b99.PNG)

## 9. Communicating Events
### What have we learned?
* A component can let its parent know that an event has happened with $emit
* A component can use an event handler with the v-on directive ( @ for short) to listen for an event emission, which can trigger a method on the parent
* A component can $emit data along with the announcement that an event has occurred
* A parent can use data emitted from its child
### Challenge
Add a button that removes the product from the cart array by emitting an event with the id of the product to be removed.
![9-communicating-events](https://user-images.githubusercontent.com/7553347/84368529-01a56d80-ac19-11ea-8a11-844d7f675e54.PNG)

## 10. Forms
### What have we learned?
* We can use the v-model directive to create two-way binding on form elements
* We can use the .number modifier to tell Vue to cast that value as a number, but there is a bug with it
* We can use the .prevent event modifier to stop the page from reloading when the form is submitted
* We can use Vue to do fairly simple custom form validation
### Challenge
Add a question to the form: “Would you recommend this product”. Then take in that response from the user via radio buttons of “yes” or “no” and add it to the productReview object, with form validation.
![10-forms](https://user-images.githubusercontent.com/7553347/84374013-bbeca300-ac20-11ea-9b23-9039819d519b.PNG)

## 11. Tabs
### What have we learned?
* Using an event bus is a common solution and you may see it in others’ Vue code, but please be aware this isn’t the best solution for communicating amongst components within your app.
* As your app grows, you’ll want to implement Vue’s own state management solution: Vuex. This is a state-management pattern and library. You’ll also learn all about Vuex in our Mastering Vuex course, where we’ll teach you how to build a production-level apps that can scale, from setting up your project using the Vue CLI all the way to deployment.
### Challenge
Create tabs for “Shipping” and “Details” that display the shipping cost and product details, respectively.
![11-tabs](https://user-images.githubusercontent.com/7553347/84540531-eaf63800-ad38-11ea-9862-54a414958d90.PNG)