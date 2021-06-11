# Progressive Enhancement & why it's so great

Progressive enhancement is a technique with which the main focus lies on the content and the structure of a website. By using progressive enhancement when building a website, we ensure that the website is accessible for everyone with every browser. It makes sure that people who use an older browser, which doesn't support CSS or JavaScript, can still use all the main functionalities on the website.

Progressive enhancement works with layers. These layers are:
- The main functionalities, purely functional
- The layout, for a better usability
- The extras, for the best experience

Usually, the first layer will be the HTML, the second the CSS and the last the JavaScript - but this doesn't have to be divided in this way. The first layer could also be, for example, a combination of HTML and CSS.

</br>

## The layers

### The functional layer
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

**image here**

---

### The usable layer
*_The layout_*

With this layer you're impoving the usability and the experience of your users. This layer should make our form a lot nicer to use. We're going to add some CSS.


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
**image here**

---

### The pleasurable layer
*_The extras_*

This layer is the cherry on top. This layer makes for the best experience for our users. This could include saving what our users have filled out in the form in the local storage. 

Laag 3: Pleasurable laag ⚙️
Dit is de laatste laag, de kers op de taart. Met deze laag heb je de beste ervaring en mis je niks. Als voorbeeld heb ik een script file aangemaakt met daarin code om de input value van het formulier in de local storage op te slaan. Dus zodra de gebruiker zijn/haar naam invult wordt dit meteen opgeslagen in de local storage. En als de gebruiker dan per ongeluk herlaad wordt het formulier netjes weer ingevuld met de voor- en achternaam wat net ervoor is opgeslagen. Als iemand geen script aan heeft staan, mist deze functie bij die gebruiker. Maar de hoofdfunctie is er nog.

```
const formInput = document.querySelectorAll('input');

formInput.forEach(item => {
      item.addEventListener('change', function addLS(){
          const key = this.name;
          const value = this.value;
          localStorage.setItem(`${key}`, `${value}`);
      });
  })

 window.addEventListener('load', function getItems() {

      const voornaam = localStorage.getItem("voornaam");
      const achternaam = localStorage.getItem("achternaam");
      const Vnaam = document.querySelector(`input[name=voornaam]`);
      const Anaam = document.querySelector(`input[name=achternaam]`);
  
      if(voornaam === null){
             // do nothing
      } else{
          Vnaam.value = `${voornaam}`;
      }

      if(achternaam === null){
          // do nothing
      } else{
         Anaam.value = `${achternaam}`;
      }
   })
```

Met het voorbeeld van een formulier is kort uitgelegd hoe de 3 lagen werken en hoe je dit dan zou kunnen opbouwen. Door te werken met lagen val je terug op de vorige laag als een gebruiker bepaalde functies uit heeft staan.

Feature detection 🔍
Feature detection is een methode om te checken of een browser bepaalde stukken code ondersteunt of niet. En andere code zou kunnen runnen als het stukje code niet wordt ondersteunt (Mozilla, 2021a). Er zijn een aantal dingen die je kunt doen om te checken of een browser het ondersteunt of niet. In javascript kan dat simpelweg met een if else statement of een kleine test. Bijvoorbeeld bij de 3de laag hierboven met de local storage kan je door middel van een test checken of een gebruiker cookies uit heeft staan of een browser heeft die cookies niet toestaat. Als cookies uit staan werkt de local storage niet.

Door het volgende stukje code in je javascript bestand te plaatsen kun je testen of de browser local storage ondersteunt:

  function localStorageDetection(){
     const test = 'test';
     try {
         localStorage.setItem(test, test);
         localStorage.removeItem(test);
         return true;
     } catch(e) {
         return false;
     }
  }
  if(localStorageDetection() === true){
         // code om localstorage te gebruiken
     } else {
         //niks doen
     }
Ik vond deze test van de local storage via deze stackoverflow pagina, https://stackoverflow.com/questions/16427636/check-if-localstorage-is-available.

Door middel van een kleine test om een item toe te voegen aan de local storage kan het script zien of het lukt of niet.Als de functie localStorageDetection false is gebeurt er niks en is de test dus false. Als er wel local storage is ondersteunt geeft de functie true terug en kan daarna in de if statement de code uitgevoerd worden met local storage.

Je kunt feature detection ook gebruiken binnen CSS met @support. Met @support kun je aangeven voor welke CSS functie je wilt checken of het support wordt via de browser en binnen dat stukje kan je dan die CSS functie gebruiken en als het niet wordt ondersteunt gebruik je een ander stukje CSS code (Mozilla, 2021b):

  @support (position: sticky) {

   nav{
      position: sticky;
          top: 0;
       }
   }
als position: sticky niet wordt ondersteunt:

  @support not (position: sticky) {

   nav{
      position: fixed;
          top: 0;
       }
   }
Met feature detection kan je dus testen of een bepaald block code ondersteunt wordt of niet, dat kan binnen CSS en Javascript. HTML hoort op alle browsers te werken.

Met dit artikel hoop ik je genoeg geïnformeerd te hebben over het opbouwen in lagen van een website en te testen of verschillende functies werken. Hierdoor kunnen alle gebruikers sowieso de belangrijkste functies binnen jouw website doen.

Bronnenlijst:
Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
Joe (2013, 7 mei). Check if localStorage is available. Stack Overflow. https://stackoverflow.com/questions/16427636/check-if-localstorage-is-available
Modernizr. (2018, 28 juli). Modernizr/Modernizr. GitHub. https://github.com/Modernizr/Modernizr/blob/master/feature-detects/storage/localstorage.js
Mozilla. (2021, 27 april). Implementing feature detection - Learn web development | MDN. https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Feature_detection
Mozilla. (2021b, mei 8). @supports - CSS: Cascading Style Sheets | MDN. https://developer.mozilla.org/en-US/docs/Web/CSS/@supports
Understanding Progressive Enhancement. (2008, 7 oktober). A List Apart. https://alistapart.com/article/understandingprogressiveenhancement/
Wikipedia contributors. (2021b, juni 3). Progressive enhancement. Wikipedia. https://en.wikipedia.org/wiki/Progressive_enhancement





---

</br>

---

## Progressive enhancement can be viewed as a cake.

![progressive_enhancement_cake](https://user-images.githubusercontent.com/57795294/110634697-8aead000-81aa-11eb-96e5-23830ad017a5.png)

We start with a regular, plain cake. This basis can be viewed as the content, consisting mainly of semantic HTML code. By writing semantic code, we ensure that each user can get to and use the content well. This basis is also the largest and most important part of our cake.

Next up, we add the frosting. This layer improves the appearance and flavor of our cake. This layer consists mostly of CSS, which ensures that the content is shown in a clearer and more user-friendly way.

Lastly, we add the decorations to our cake. The decorations make for the best user experience: a real piece of cake. We can view these decorations as our JavaScript.

Without our frosting and decorations, our plain cake can still be eaten - but the additional layers improve the user experience. This is progressive enhancement.

</br>

---

## Why it's so great

Progressive enhancement is great, because you need to think about the most important features and functionalities of your product first. By doing so, you're creating a strudy foundation to start with. If one of your additional features doesn't work in a certain browser, you can always fall back to this strudy foundation you've created. You never know which one of your users is using which browser on which device, so making sure the most important functionalities are available to everyone makes your website usable for everyone.

