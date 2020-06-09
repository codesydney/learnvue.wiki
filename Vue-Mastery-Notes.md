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
Add a link to your data object, and use v-bind to sync it up with an anchor tag in your HTML. Hint: you’ll be binding to the href attribute. NOTE: Because it’s so common, there’s a shorthand for v-bind, and it’s just a colon :
![2-attribute-binding](https://user-images.githubusercontent.com/7553347/84030484-7a1cec00-a9d7-11ea-90a3-1af50dff5d0b.PNG)

## 3. Conditional Rendering
Add an onSale property to the product’s data that is used to conditionally render a span that says “On Sale!”
![3-conditional-rendering](https://user-images.githubusercontent.com/7553347/84031479-172c5480-a9d9-11ea-878c-9f1f43f6e90b.PNG)

## 4. List Rendering
Add an array of sizes to the data and use v-for to display them in a list.
![8-components](https://user-images.githubusercontent.com/7553347/84143626-3dfe8f80-aa9a-11ea-8ffb-723109a62b99.PNG)

![4-list-rendering](https://user-images.githubusercontent.com/7553347/84033006-902cab80-a9db-11ea-9d3c-a91502fb21eb.PNG)

## 5. Event Handling
Create a new button and method to decrement the value of cart.NOTE: Because it’s so common, there’s a shorthand for v-on, and it’s just an @ sign
![5-event-handling](https://user-images.githubusercontent.com/7553347/84034589-e0a50880-a9dd-11ea-9822-f5b35d2a5898.PNG)

## 6. Class & Style Binding
When inStock is false, bind a class to the “Out of Stock” p tag that adds text-decoration: line-through to that element.
![6-class-and-stylebinding](https://user-images.githubusercontent.com/7553347/84135907-e22e0980-aa8d-11ea-9866-98b3fdf6a5e6.PNG)

## 7. Computed Properties
Add a new boolean data property onSale and create a computed property that takes brand, product and onSale and prints out a string whenever onSale is true.
![7-computed-properties](https://user-images.githubusercontent.com/7553347/84139306-f88a9400-aa92-11ea-93e2-aee12e009fc2.PNG)

## 8. Components
Create a new component for product-details with a prop of details.
![8-components](https://user-images.githubusercontent.com/7553347/84143626-3dfe8f80-aa9a-11ea-8ffb-723109a62b99.PNG)

