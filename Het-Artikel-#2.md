# :crown: Progressive Enhancement & why it's so great :crown:

Progressive enhancement is a technique with which the main focus lies on the content and the structure of a website. By using progressive enhancement when building a website, we ensure that the website is accessible for everyone with every browser. It makes sure that people who use an older browser, which doesn't support CSS or JavaScript, can still use all the main functionalities on the website.

Progressive enhancement works with layers. These layers are:
- The main functionalities, purely functional
- The layout, for a better usability
- The extras, for the best experience

Usually, the first layer will be the HTML, the second the CSS and the last the JavaScript - but this doesn't have to be divided in this way. The first layer could also be, for example, a combination of HTML and CSS.

</br>

## :open_file_folder: The layers

### 🔨 The functional layer
*_The main functionalities_*

This layer needs to be available to everyone is every browser. You'll need to figure out what the is that you users are trying to achieve on your website (Gustafson, 2008). This could be to make sure they can fill out a form, which needs to be sent. You would start with your HTML, aka your content.

This most important functionality here, is that the suer needs to be able to fill out their name and send it to the server. 


```
<form action="/" method=”post”>
  <label for="name">Name</label>
  <input type="text" id="name" name="name" placeholder="Jane">

  <label for="surname">Surname</label>
  <input type="text" id="surname" name="surname" placeholder="Doe">

  <button type="submit">Submit</button>
</form>
```

![pe_html](https://user-images.githubusercontent.com/57795294/121703473-286bdd80-cad3-11eb-8101-a7285189b521.PNG)

---

### :sparkles: The usable layer
*_The layout_*

With this layer you're impoving the usability and the experience of your users. This layer should make our form a lot nicer to use. We're going to add some CSS. If our user has CSS turned off, the form won't look so nice - but they'll still be able to fill the form out just fine.


```
* { 
  font-family: 'Nunito', sans-serif; 
  color: #3D3D3D;
}

form {
  margin: 0 auto; 
  display: flex; 
  flex-direction: column; 
  width: 250px; 
  margin-top: 250px; 
  background-color: #BDE3F9;
  padding: 3em; 
  border-radius: 10px; 
}

form label {
  font-size: 1.1rem;
  line-height: 1.5rem;
}

form input {
  width: auto;
  height: 1.5rem;
  border-radius: 10px; 
  border: #97D9FF solid 0.5px; 
  box-shadow: 3px 3px 4px rgba(0, 0, 0, 0.15);
  padding: 10px; 
  margin-bottom: 15px; 
}

form input::placeholder {
  font-size: 0.85rem;
  font-weight: 400;
}

form button {
  width: auto;
  height: 2.75rem;
  font-size: 1.1rem;
  border: none; 
  background-color: #46A6DE;
  border-radius: 10px; 
  box-shadow: 3px 3px 4px rgba(0, 0, 0, 0.15);
  margin-top: 1rem;
}
```

![pe_css](https://user-images.githubusercontent.com/57795294/121703471-286bdd80-cad3-11eb-9ad0-0e21f4958b4f.PNG)

---

### :rose: The pleasurable layer
*_The extras_*

This layer is the cherry on top. This layer makes for the best experience for our users. This could include saving what our users have filled out in the form in the local storage. By doing so, all our user's input will be saved, even if they accidentally reload the page. If our user has JavaScript turned off, this feature will be gone - but they'll still be able to fill the form out just fine.

```
window.onload = () => {

  // show localStorage in input fields
  populateValues();

  // select all buttons 
  const buttons = document.querySelectorAll('button');

  // for each button, listen to on click event
  // and execute function
  buttons.forEach(button => {
    button.onclick = onButtonClick;
  })
};


// function to set items in to localStorage (with button click above)
const onButtonClick = (event) => {

  // select the clicked button
  const button = event.currentTarget;

  // select the form in which that button is located
  const form = button.parentElement;

  // select all input fields inside that form
  const inputs = form.querySelectorAll('input');

  inputs.forEach(input => {

    // if there's a value, then put it in localStorage
    if (input.name)
      localStorage.setItem(input.name, input.value);
  })
};


// fill input fiels with values (if they are in localStorage)
const populateValues = () => {

  // select all input fields on the page
  const inputs = document.querySelectorAll('input');

  inputs.forEach(input => {

    // get the localStorage values
    const item = localStorage.getItem(input.name)

    // if there's an item, put it in the input field 
    if (item) input.value = item;
  })
};
```

</br>

---

## :cake: Progressive enhancement can be viewed as a cake.

![progressive_enhancement_cake](https://user-images.githubusercontent.com/57795294/110634697-8aead000-81aa-11eb-96e5-23830ad017a5.png)

We start with a regular, plain cake. This basis can be viewed as the content, consisting mainly of semantic HTML code. By writing semantic code, we ensure that each user can get to and use the content well. This basis is also the largest and most important part of our cake.

Next up, we add the frosting. This layer improves the appearance and flavor of our cake. This layer consists mostly of CSS, which ensures that the content is shown in a clearer and more user-friendly way.

Lastly, we add the decorations to our cake. The decorations make for the best user experience: a real piece of cake. We can view these decorations as our JavaScript.


Without our frosting and decorations, our plain cake can still be eaten - but the additional layers improve the user experience. This is progressive enhancement.

</br>

---

## :monocle_face: Why it's so great

Progressive enhancement is great, because you need to think about the most important features and functionalities of your product first. By doing so, you're creating a strudy foundation to start with. If one of your additional features doesn't work in a certain browser, you can always fall back to this strudy foundation you've created. You never know which one of your users is using which browser on which device, so making sure the most important functionalities are available to everyone makes your website usable for everyone.

---

## :books: Sources

- Dwyer, S. (2009, Arpil 22). Progressive Enhancement: What It Is, And How To Use It? [Smashing Magazine.](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
- Gustafson, A. (2008, October 7). Understanding Progressive Enhancement. [A List Apart.](https://alistapart.com/article/understandingprogressiveenhancement/)

