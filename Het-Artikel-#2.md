# 🥇 Z-index and CSS variables

## 😵 What even IS z-index?
Z-index is a nice trick to place an element above or below another element on the page. It tells an element on what layer on the page they should 'live'. An element with a z-index of 3 will therefore be placed 'on top' of an element with a z-index of 2 or lower. Z-index is commonly used in folded-out hamburger menus and navigation bar.

</br>

---

## 🔥 The z-index hell
![z-index](https://user-images.githubusercontent.com/57795294/121777476-94f9e180-cb92-11eb-984f-ab668320297c.png)

Eventhough z-index is widely used by many developers, it also causes a lot of problems for these developers.  
When you add a z-index to a lot of your elements, your project could become very cluttered very quickly. You will often see developers give an element a z-index of 100, simply because they don't remember the z-index of the element that they want to be below the new one. If they then later on want to place an element _on top_ of that element with z-index 100, they will most likely try their trusted z-index 100 again on this element. When that doesn't work - the panick sets in. We have now entered the *_z-index hell_*.  

</br>

The quick fix? Just give in a z-index of 200 and hope you never have to place anything on top of it ever again.  
The _actual_ fix? CSS variables.

</br>

---

## 💯 Using CSS variables for z-index
Most developers know some CSS, and most of those developers have probably already worked with CSS variables in their projects. I'll give you a quick explanation. CSS variables are custom properties you create in your CSS. They are great for keeping code dry, clean and organized. These custom properties can be used for widths, heights, font sizes, background gradients - anything really. I almost always use custom properties for my colors, like below.

```css
:root {
  --white: #FFFFFF;
  --off-white: #FAFCFB;
  --off-black: #131313;
  --regular-green: #4C9879;
  --dark-green: #3C7E63;
}

header {
  background-color: var(--regular-green);
}
```

Using custom properties improves consistency between your different elements, because you can call the property later on in your code. This makes it easily reusable and allows everything to be modified in one place. If I wanted to, for example, use a different shade of green, I'd only have to change it at my custom property in the `:root`.

</br>

Back to the z-indexes, because custom properties are great for this too. Custom properties make it easy to define multiple z-indexes, with easy names such as 'header' and 'image'. 

</br>

---

## 😎 Cool. But how?
The code below shows how you can create an easy solution for your personal z-index hell. By using this method, it's easier to keep your code dry, clean and organized. Adjustments to you z-indexes is also so much easier now, because they're all living in the same place in your code. 

</br>

```css
:root {
  --z-header: 3;
  --z-nav: 2;
  --z-img: 1;

header {
  z-index: var(--z-header);
}

nav {
  z-index: var(--z-nav);
}

img {
  z-index: var(--z-img);
}
```

</br>

Here you can see I've created multiple CSS variables in my `:root` pseudoclass at the very top of my file. This pseudoclass ensures that the veriables are available throughout all my linked HTML and CSS files. This means I can use them later on in my code and in different files as well. If you plan on defining your variables in one file and using them in another, it's important to keep in mind that the files containing your custom properties is loaded before your other CSS files. If this file isn't loaded first, your custom properties may not be usable.

---