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

# [Bouwen 🌀 - Prefers reduced motion]()

Ik heb twee animaties gebouwd die nog geoptimaliseerd konden worden op basis van de gebruiker zijn voorkeur voor 'Reduce motion'. Dus hier heb ik een oplossing voor bedacht aan de hand van ```progressive enhancement```. Het eerste voorbeeld is een scroll driven progress bar gemaakt met CSS scroll driven animations en in het tweede voorbeeld is het een attentie vragende call to action wat misschien vervelend kan zijn voor mensen die graag geen motion/animaties zien of dit eventueel erg afleidend vinden.  

> Voorbeeld 1
```css
@media (prefers-reduced-motion: no-preference) {
    
    @supports(animation-timeline: scroll()){

        .progress {
            animation:
            scaleProgress auto linear,
            colorChange auto linear;
            animation-timeline: scroll(root);
            position: fixed;
            left: 0; bottom: 0;
            width: 100%; height: .5em;
            background: var(--accent-color-purple);
            transform-origin: 0 50%;
        }
    }
}

@media (prefers-reduced-motion: reduce) {
    
    .progress{
        display: none;
    }
}
```

> Voorbeeld 2 
```css
    @media (prefers-reduced-motion: no-preference) {

        .moreProductsBtn {
            border: 1px solid var(--accent-color-green);
            padding: 1.5em;
            animation: jump 2s infinite;
        }
    }


    @media (prefers-reduced-motion: reduce){

        .moreProductsBtn {
            border: 1px solid var(--accent-color-green);
            padding: 1.5em;
        }

    }
```
***

# [Ontwerpen 🌀 - Bijpassende footer voor webshop]()

[Analyseren 🌀]() : Na het bouwen van de basis van de website kwam ik erachter dat er iets miste in het design wat we gekregen hadden en dat was een footer. Ik heb hiervoor even kort nagedacht en snel een oplossing voor ontworpen en gerealiseerd. In de footer probeer ik de werknemers te motiveren en te laten weten dat TouchTribe eventueel open staat voor product verzoeken die werknemers graag op de webshop zouden willen zien. Bekijk in de foto hieronder de uitwerking in Figma.

<img width="550" src="https://github.com/Jason2426/s12-touchtribe/assets/143999883/985df9b9-19b0-4782-b154-80d6a6540e43">

# [Bouwen 🌀 - Footer voor webshop]()

Bekijk hier de commits voor het bouwen van de footer : [Commits - bouwen footer](https://github.com/Jason2426/s12-touchtribe/commits/main/?since=2024-06-19&until=2024-06-20)

*** 

# [Sprint Review met Opdrachtgevers]()
we nearing da end fuckah

20 Juni. 

***

# [Reflection & Review](https://github.com/Jason2426/s12-touchtribe/wiki/Reflection-&-Review)



