# [Analyseren - C1 🌀]()

### **Sprintplanning TouchTribe 04-06-2024**

[Briefing](https://docs.google.com/document/d/1MPLBwydibZKWXMIPwCN840DBly0bbCNDpk_cQ-45Usg/edit)

Op 4 Juni zijn we langs gegaan bij TouchTribe in Amsterdam, we hebben een gesprek gehad met Linda en Ezra over het project en hebben nogmaals de requirements besproken die al in de briefing stonden om alles duidelijker te maken. Daarnaast heeft Ezra uitgelegd hoe Contentful en Commerce werken en hoe wij dit zouden kunnen toepassen. We hebben als groep ook doorgevraagd naar onduidelijkheden bijvoorbeeld hoe Commerce en Contentful samen gebruikt kan worden en of ze nog wensen hadden voor bepaalde animaties. 

[Debriefing](https://docs.google.com/document/d/1MPLBwydibZKWXMIPwCN840DBly0bbCNDpk_cQ-45Usg/edit)

Na de briefing gehad te hebben zijn we gelijk de debriefing gaan schrijven die je in bovenstaande link kunt lezen. 


***

# [Ontwerp - C1 🌀]()

De opdrachtgevers hadden al een design voor desktop gemaakt die je in onderstaande foto kunt zien maar ze hadden nog geen design voor mobiel gemaakt en daar ben ik ook mee begonnen, ik heb allereerst een UML diagram schets gemaakt en daarna een paar idee / breakdown schetsen. 

<img width="500" alt="Screenshot" src="https://github.com/Jason2426/s12-touchtribe/assets/143999883/257cd407-5667-42c9-a987-5553ac5df08e">

<img width="500" src="https://github.com/Jason2426/s12-touchtribe/assets/143999883/adc2fa98-b5a2-4738-9b18-a1b9f65d7062"> Idee schets

<img width="500" src="https://github.com/Jason2426/s12-touchtribe/assets/143999883/fb756a0b-77ca-4946-9b8f-b1aae2631d5e">


[Figma - Mobiel Design - Prototype 📱](https://www.figma.com/proto/EVEdJxPanVTktJhfTRIsqw/TouchTribe?page-id=1%3A567&node-id=1-568&viewport=811%2C557%2C0.4&t=7ekarBUzCI7U3MkU-1&scaling=scale-down)


***

# [Analyseren - C2 🌀 ]()

We hebben als groepje onderzocht hoe we de API data konden ophalen. Allereerst hebben we de [Rest Api Data Documentatie](https://www.contentful.com/developers/docs/references/content-delivery-api/#/introduction/authentication) van contentful samen doorgenomen en daarna een [API Key](https://www.contentful.com/developers/docs/references/authentication/#the-content-management-api) aangemaakt om bij de JSON data te kunnen komen. Na ook manieren gelezen te hebben voor het filteren zijn we bij deze link gekomen waar de items in staan : [Link met items in JSON](https://cdn.contentful.com/spaces/x2maf5pkzgmb/entries/?access_token=VcJDwIe2eizDEjIwdVdDsF7tcQZ-0_uIrcP4BiDULsg&content_type=product&select=fields)

Ook hebben we gezamenlijk een item toegevoegd in de Database om dit te testen want er misten nog een aantal producten die we volgends de opdrachtgevers er zelf in moesten zetten en dit was gelukt. Dit hebben we gedaan in de CMS van Contentful. 

<img width="750" src="https://github.com/Jason2426/s12-touchtribe/assets/143999883/2b1437ca-c412-46a1-a44b-12a56d806c5b">

***

# [Bouwen - C1 🌀]()

Ik ben mobile first begonnen want dat was ook een van de randvoorwaarden voor de opdrachtgevers. Aan de hand van mijn breakdown schetsen en het [design](https://www.figma.com/proto/EVEdJxPanVTktJhfTRIsqw/TouchTribe?page-id=1%3A567&node-id=1-568&viewport=811%2C557%2C0.4&t=7ekarBUzCI7U3MkU-1&scaling=scale-down) wat ik uiteindelijk in Figma heb uitgewerkt ben ik eerst de HTML gaan schrijven en daarna styling gaan toevoegen. Bekijk in de onderstaande links de commits die ik heb gedaan tijdens het bouwen.  

### [Commits 06-06-2024](https://github.com/Jason2426/s12-touchtribe/commits/main/?since=2024-06-06&until=2024-06-06)

## [Testen - C1 🌀]()

Het testen van data ophalen debuggen / ... verschillende console logs.

Tijdens het toevoegen van styling heb ik net zoals ik altijd doe de browser open op mijn tweede scherm en kijk/test ik gelijk of alles mooi staat zoals ik wil. Ik ben twee sprints geleden erachter gekomen dat je je lokale website ook op je telefoon kunt bekijken d.m.v je ip adres in te vullen in de url bar en dan dubbele punt de poortnummer dus voorbeeld : 192.156.3.14:2024. Bekijk in de video hieronder een demo van de 'highlight section' op mobiel.

https://github.com/Jason2426/s12-touchtribe/assets/143999883/726f8843-d226-4140-ad60-de55f49962f5


*** 

## [Bouwen - C2 🌀]()

Na het testen ben ik verder gegaan met het bouwen van de section onder de highlighted item voor mobile. Bekijk in de onderstaande link de commits tijdens het bouwen van deze section. (Titel van de commit is per ongeluk verkeerd geschreven)

[Commits tijdens bouwen rest of products section / Mobile](https://github.com/Jason2426/s12-touchtribe/commit/fe0d5326025dd52e0f6b3f1116d852d55ab359ab)

***

# [S12-W2-2024 ⏩](https://github.com/Jason2426/s12-touchtribe/wiki/Week-2-%E2%80%90-%F0%9F%8C%80)
> Sprint 12 / Week 2

