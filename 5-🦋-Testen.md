# Code/Design Review | 12-01-2024

Vandaag heb ik met Seijno, Anna-Kyra en Lemuel van team GRRR gezeten om naar elkaars code & design te kijken. We hebben elkaar tips en tops gegeven aan de hand van issues en deze heb ik dan ook verwerkt. Wat betreft de issues was dit allemaal voor mijn code, behalve 1 issue die ging over het kleurcontrast van het logo en achtergrond. Bovendien heb ik ook de feedback die ik heb ontvangen van Joost via Portflow geschreven in een issue en deze verwerkt. 

|[Klik hier voor de issues](https://github.com/zainablfz/the-startup-responsive-interactieve-website/issues?q=is%3Aissue+is%3Aclosed/)|
|---|



# Code/Design Review | 19-01-2024

**Feedback**:

* Section heeft geen heading
* Bad value for width & height
* Feedback Joost: Ontbreekt nog H1 heading en niet elke section/article element heeft een eigen heading. 
* Feedback Joost: Je kan ook het `<modal>` element gebruiken! Ipv het article.modal

[Bekijk hier hoe ik deze feedback heb verwerkt in mijn code!](https://github.com/zainablfz/the-startup-responsive-interactieve-website/wiki/3-%F0%9F%A6%8B-Bouwen#code-review-1901)



## User Tests

### Testplan

**Maak een lijst met taken die je wilt testen**

* De gebruiker heeft een duidelijk overzicht van de blogs en kan naar de blog waarin diegene geïnteresseerd in is. 
* Na het lezen van een blog, kan de gebruiker zich abonneren op de maandelijkse nieuwsletter. 

**Verander de taken in scenario's**

Je bent als frontend/backend developer en/of als desktop user geïnteresseerd in bepaalde onderwerpen van het web. Je zou hier graag meer over willen lezen en up-to-date gehouden worden wanneer er een nieuwe blog geplaatst wordt.


### Resultaten usertests

Ik heb ervoor gekozen om usertests te doen met 2 klasgenoten en 1 tweedejaars, zodat ik hier het maximale uit kan halen om zoveel mogelijk feedback te krijgen om mijn website te verbeteren.

`Gebruiker 1`: Er is een duidelijk overzicht van de blogs en kon de subscribe knop makkelijk vinden om te abonneren op de nieuwsletter. 

`Gebruiker 2`: De blogs kwamen in een tijdlijn gecombineerd met animatie onder elkaar te staan waardoor je een duidelijk overzicht kreeg.  Je ziet goed de abonneer knop rechts boven in het scherm.

`Gebruiker 3` (tweedejaars): Ik zag een tijdlijn met cards en informatie erin. Het was eerst niet duidelijk dat het over blogs ging. Misschien dat je erboven iets kan schrijven van 'blogs' of iets dergelijks. De subscribe knop was goed te vinden en de interactie werkt goed. Alleen de submit button werkt nog niet. Hierbij kan je nog een popup maken met dat het gelukt is om aan te melden voor de nieuwsbrief. 


# Toegankelijkheid

## Lighthouse 

Ik heb een Lighthouse test uitgevoerd voor mobiele versie en desktop versie. Dit waren de resultaten:

**Mobiele versie**
<img width="391" alt="Scherm­afbeelding 2024-01-23 om 23 23 32" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/fa03470e-10a2-4cdb-b2eb-f9c4a00d494f">

**Desktop versie**
<img width="392" alt="Scherm­afbeelding 2024-01-23 om 23 24 29" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/838c708a-eb74-4bbb-b008-0a6d792bbb17">

Ze hebben allebei score 100 gehaald op de Lighthouse test! 🎉


