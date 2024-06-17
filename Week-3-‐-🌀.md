# [Bouwen 🌀 - Language preference functie]()

Omdat ik nog geen _client side JS_ had geschreven heb ik zelf even een kleine functie bedacht waar een stukje tekst veranderd op basis van de browsers taal voorkeur ook natuurlijk gebouwd aan de hand van PE. Ik heb voor deze functie gebruik gemaakt van de **[navigator.language](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/language)** property in JS. Bekijk hieronder de code voor de functie. 

```html
 <label id="see-more-products" data-en="See more products" data-nl="Bekijk meer producten" data-es="Ver más productos" data-fr="Voir plus de produits">Bekijk meer producten</label>
```

```js
// Check de voorkeurstaal 
const userPreferredLanguage = navigator.language || navigator.userLanguage;
const seeMoreProductsLabel = document.getElementById('see-more-products');
let translatedText = seeMoreProductsLabel.getAttribute(`data-${userPreferredLanguage.substr(0, 2)}`);

document.addEventListener("DOMContentLoaded", function() {

    //Test/Dubbelcheck taalvoorkeur
    console.log(userPreferredLanguage);
    
    // Standaard naar NL als de taal niet wordt ondersteund
    if (!translatedText) {
        translatedText = seeMoreProductsLabel.getAttribute('data-nl');
    }

    seeMoreProductsLabel.textContent = translatedText;
});
```


# [Testen 🌀 - Language preference testen ]()

https://github.com/Jason2426/s12-touchtribe/assets/143999883/73cdcfd7-50e7-4056-ae36-80a8c0ce60ed

***

# [Bouwen - CSS Refactor - 🌀]()

