# [Ontwerpen C1 - 🌀]()

Na de mobiele versie afgemaakt te hebben ben ik begonnen met het herontwerpen van het desktop design die we al gekregen hadden. Hierin heb ik een aantal aanpassingen gedaan waarvan ik vond dat het er visueel beter uit zou zien en ook tegelijkertijd functioneel handiger zou zijn voor de eindgebruiker bijvoorbeeld aanpassingen in de ```visuele hierarchie``` en de 'bekijk meer producten' call to action voor betere ```user feedback.```

Daarnaast heb ik voor mobiel ook al verschillende ```UI states``` voor de call to actions toegevoegd, die ik gelijk heb getest in de browser.

Bekijk in de onderstaande demo het redesign wat ik heb gemaakt in [Figma](https://www.figma.com/design/EVEdJxPanVTktJhfTRIsqw/TouchTribe?node-id=0-1&t=MXEMUugq1UMT2WlG-1).


https://github.com/Jason2426/s12-touchtribe/assets/143999883/142e6753-5d98-4f8b-9868-7e4b06e01722

***

# 

# [Bouwen C1 - 🌀]()

Het bouwen van de desktop versie heb ik geprobeerd te doen aan de hand van de browser inspector en ```Polypane``` zodat ik gelijk kon zien en [testen 🌀]() of alles goed stond voor verschillende schermen. Bekijk in [deze link](https://github.com/Jason2426/s12-touchtribe/commits/main/?since=2024-06-11&until=2024-06-11) de commits voor het bouwen van de desktop versie. Over het algemeen was het makkelijk om de desktop versie te maken en heb niet veel regels aan CSS hoeven toe te voegen wat natuurlijk goed is voor de performance en andere dingen.

- Desktop styling in @media query toegevoegd
- Gelijk **getest** met polypane of alles naar wens stond
- CSS Nesting weggehaald voor een betere toegankelijkheid
- Rest of products section slice toegevoegd zodat eerste product niet nog een keer word laten zien

Bekijk in onderstaande demo hoe ik de desktop versie heb getest met Polypane (Dit heb ik tijdens het bouwen gedaan)

https://github.com/Jason2426/s12-touchtribe/assets/143999883/7ceb4cbc-b383-47b1-96dc-39e9a45d8940

***

# [Analyseren C1 - 🌀]()

Wat er nog gedaan moet worden.

- Animaties / scroll animaties toevoegen om de site interactief te maken.
- Correcte data ophalen in ServerJS.
- Lighthouse & PageSpeed tests en verbeteringen.
- Prototype product aan winkelmand toevoegen maken.
- Commerce layer db inrichten en linken aan producten voor prijzen (tokens).
- Prijzen koppelen aan betreffende producten.

### CSS Scroll driven progress bar 
Ik wilde al een tijdje voor mijn vorige projecten ```CSS scroll driven animations``` uitproberen en onder de knie krijgen maar daar heb ik helaas de tijd niet voor kunnen vinden. Na **Pre-CSS day** heb ik een nog duidelijker beeld gekregen over scroll driven animations. Ik wil voor dit project een aantal van dit soort animaties toevoegen om de site levendiger en meer interactief te maken, dus ik ben begonnen met een scroll driven progress bar. 

### [Can I use check - Animation-timeline:scroll](https://caniuse.com/?search=animation-timeline%3A%20scroll())

***

# [Bouwen C2 - 🌀]()

Omdat CSS scroll driven animations nog redelijk nieuw zijn en nog niet support wordt door de meerderheid van de browser heb ik gebruik gemaakt van feature detection zodat het ```PE``` is en dus als de browser het niet support dan word het niet getoond/uitgevoerd. Hieronder laat ik zien hoe eenvoudig het is om een progress bar toe te voegen aan de hand van scroll driven animations.

### [Scroll driven progress bar in CSS 📊](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations) 

```html 
<div class="progress"></div>
```

```css
/* PE */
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

@keyframes scaleProgress {
    0% {
      transform: scaleX(0);
    }
    100% {
      transform: scaleX(1);
    }
}

@keyframes colorChange {

    50% {
      background-color: var(--accent-color-purple);
    }
    100% {
      background-color: var(--accent-color-green);
    }
}
```
***

# [Integreren C1 - 🌀]()

Alvast de site live gezet via render.com om te testen met bijvoorbeeld PageSpeed en zodat ik het niet zou vergeten aan het eind. 

[Live link - TouchTribe Webshop 🔗](https://s12-touchtribe.onrender.com/)

*** 

# [Bouwen C3 - 🌀]()

Omdat ik nog niet de juiste data uit de api heb kunnen halen en koppelen ben ik dit gaan proberen. Uiteindeljk heeft Boudewijn (Developer van TouchTribe) ons geholpen op aanvraag om de juist productinformatie op te halen. Bekijk hieronder de server code ervoor.

```js 
// Fetch the configurable products from Contentful
const configurableProductsResponse = await fetchJson(apiURL);
const configurableProducts = configurableProductsResponse.items; // Extract the items array from the response

// Fetch the simple products from Contentful
const simpleProductsResponse = await fetchJson(apiProductURL);
const simpleProducts = simpleProductsResponse.items; // Extract the items array from the response

/* Routes */

app.get('/', function(request, response){
    // Combine configurable products with their corresponding simple products
      const combinedProduct = configurableProducts.map((config) => {
    
        // Find the corresponding simple product
        const simple = simpleProducts.find(
          (simple) => simple.sys.id == config.fields.products[0].sys.id
        );
    
        // Return an object combining information from both products
        return {
          id: config.sys.id,
          name: config.fields.title,
          image: simple.fields.primaryImage.sys,
          size: simple.fields.size,
          description: simple.fields.description,
        };
      });
      console.log(combinedProduct);
      response.render("index", {
        products: combinedProduct, // Pass combinedProduct as 'products' to the EJS template
      });
    });
```

***

# [Testen C1 - 🌀]()

Na de Lighthouse & PageSpeed uitgevoerd te hebben ben ik verschillende dingen gaan aanpassen om de performance en de toegankelijkheid te verberteren.

### Performance verbeteren 🚀 

Images aanbieden in verschillende formats tegelijkertijd ook een goed voorbeeld van ```progressive enhancement```.

```html
                    <picture>
                        <source srcset="/assets/IMG_test.webp" type="image/webp">
                        <source srcset="/assets/IMG_test.avif" type="image/avif">
                        <img src="/assets/IMG_test.jpeg" loading="lazy">
                    </picture>
```

### Toegankelijkheid verbeteren :accessibility: 

Aria labels en roles toegevoegd aan de  buttons en daarnaast ook id veranderd naar class="cartBtn" om verwarring voor de browser te voorkomen. 

```html 
                        <button class="cartBtn" onclick="addCart()" aria-label="Add to shopping cart" role="button">
                            <svg width="25" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path d="M6.29977 5H21L19 12H7.37671M20 16H8L6 3H3M9 20C9 20.5523 8.55228 21 8 21C7.44772 21 7 20.5523 7 20C7 
                              19.4477 7.44772 19 8 19C8.55228 19 9 19.4477 9 20ZM20 20C20 20.5523 19.5523 21 19 21C18.4477 21 18 20.5523 18 
                              20C18 19.4477 18.4477 19 19 19C19.5523 19 20 19.4477 20 20Z" stroke="#000000" stroke-width="2" stroke- 
                              linecap="round" stroke-linejoin="round"/>
                            </svg>
                        </button>
```

```html
                       <button class="moreProductsBtn" aria-label="See more products" role="button">
                            <svg width="15" height="15" viewBox="0 0 12 15" fill="" xmlns="http://www.w3.org/2000/svg">
                                <path fill-rule="evenodd" clip-rule="evenodd" d="M0.0629883 3.17131L1.93707 0.828705L6.00003 4.07801L10.063 
                                  0.828705L11.9371 3.17131L6.00003 7.92095L0.0629883 3.17131ZM0.0629883 10.1713L1.93707 7.8287L6.00003 
                                  11.078L10.063 7.8287L11.9371 10.1713L6.00003 14.9209L0.0629883 10.1713Z" fill="white"/>
                            </svg>
                        </button>
```

Kleur veranderd van de product beschrijving zodat de contrast ratio goed genoeg is.

```css
.product-description > p {
            font-weight: lighter;
            font-size: 1.3em;
            color: #4e4e4e;
            margin: 1em 0;
        }
```

Door deze paar veranderingen heb ik de toegankelijkheid volgens de test van 76 naar een score van 100 gebracht. Voor de performance verschillen de scores per keer dat ik dit test maar hier zal ik de volgende week nog voor kijken of ik dit kan verbeteren.

[PageSpeed resultaten](https://pagespeed.web.dev/analysis/https-s12-touchtribe-onrender-com/8j18u17dou?form_factor=desktop)

<img width="500" alt="Screenshot 2024-06-16 at 00 38 15" src="https://github.com/Jason2426/s12-touchtribe/assets/143999883/47fcd8be-ac47-4c61-88bc-163eb9fbd27a">

***

# [S12-W3-2024 ⏩](https://github.com/Jason2426/s12-touchtribe/wiki/Week-3-%E2%80%90-%F0%9F%8C%80)]()





