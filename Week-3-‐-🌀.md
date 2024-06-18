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

    console.log(userPreferredLanguage);
    
      // Werk de tekstinhoud bij als er een vertaling is
      if (translatedText) {
        seeMoreProductsLabel.textContent = translatedText;
    }
});
```


# [Testen 🌀 - Language preference testen ]()

https://github.com/Jason2426/s12-touchtribe/assets/143999883/73cdcfd7-50e7-4056-ae36-80a8c0ce60ed

***

# [Bouwen 🌀 - CSS refactor]()

### Custom Properties 🛃 

Extra CSS variables aangemaakt voor verschillende spacings en ook voor kleuren. Ik merkte dat ik op meerdere plekken deze waardes gebruikte maintainability. 

```css
:root {
    --main-bg-color : #121212;
    --accent-color-purple: #8F62EC;
    --accent-color-green: #01DECA;
    --white : #fff;

}

body {
    background-color: var(--main-bg-color);
}

main {
    --default-spacing : 1em;
    --large-spacing : 2.5em;
    margin-top: 5em;
}
```

### Onnodige CSS verwijderd 🗑️ 

Onnodige comments, keyframe animations en meer verwijderd om de performance te verbeteren. [Removed unnecessary CSS - Commit](https://github.com/Jason2426/s12-touchtribe/commit/4b2918ba79a56b6f3f4cdfa829d935973f04ed5e)
