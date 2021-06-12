# Z-index

## What even IS z-index?
Z-index is a nice trick to place an element above or below another element on the page. It tells an element on what layer on the page they should 'live'. An element with a z-index of 3 will therefore be placed 'on top' of an element with a z-index of 2 or lower. Z-index is commonly used in folded-out hamburger menus and navigation bar.

## The z-index hell
![z-index](https://user-images.githubusercontent.com/57795294/121777414-32a0e100-cb92-11eb-9753-d0d5b8a7bd14.png)

The problem of z-index
Z-index is widely used, but that also immediately causes many problems. When you have many elements that contain a z-index, a project can quickly become cluttered. If you then want to add an element, it becomes a guess for a suitable z-index, because it should, for example, be placed below the navigation but above that beautiful image of which you no longer know the z-index. This problem can be easily addressed, making your code clearer, and also very easy to modify.

CSS variables
Most people with knowledge of CSS have probably heard of or worked with CSS variables somewhere. CSS variables are custom properties that you can create in your CSS and use later in your code. These custom properties can contain anything from a width of 30vw to a background gradient, so they can also store a z-index. The custom properties improve consistency between different elements, because you can call the properties later in your code, making it easily reusable and allowing everything to be modified in one place. Custom properties also make it easy to define multiple z-indexes, with names like "nav" and "image" for example. These variables are then easy to call on your elements later in the code.

Example of simplified Z-index
The example below shows how you can approach the Z-index in a better way. Applying this method makes it easier to maintain an overview, and makes adjustments to Z-indexes easier because it's all defined in the same place. css Above, several CSS variables are created, in the pseudoclass :root, which is defined at the top of the file. This pseudoclass ensures that the variables are available throughout the linked HTML & CSS document. These variables can then be used at a later point in the code, as shown above. This approach can be further elaborated, for example by creating another CSS file. It is then possible to define the variables in your own file, and use them in the other CSS files. However, it is important with this approach to load the Z-index file before loading other CSS files, otherwise the variables may not be usable.