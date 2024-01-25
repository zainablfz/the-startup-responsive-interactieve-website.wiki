# Basis


## Code Conventies

Ik heb voor mezelf 5 conventies uitgekozen waaraan ik mij ga houden tijdens het bouwen van mijn website om mijn code zo overzichtelijk mogelijk te houden. 

1. Indentation
> Gebruik 2 spaces per keer en geen tabs, of een mix van beide. 

✔︎ 
```HTML
 <section>
   <h1>Voorbeeld</h1>
 </section>
```


✗ 
```HTML
 <section>
     <h1>Voorbeeld</h1>
 </section>
```

2. Remove trailing white spaces
> Geen onnodige spaties 

✔︎ 
``` HTML
 <p>Voorbeeld</p> 
```


✗ 
``` HTML
 <p>Voorbeeld </p> 
```


3. Capitalization
> Geen hoofdletters gebruiken

✔︎ 
``` HTML
<section class= "overzicht-cards">
</section>
```

✗
``` HTML
<section class= "Overzicht-Cards">
</section>
```


4. Property Name Stops

✔︎
``` CSS
h1 {
  font-weight: bold;
}
```

✗
``` CSS
h1 {
  font-weight:bold;
}
```

5. HTML Validity
> Gebruik valide HTML. 

✔︎
``` HTML
<section>
<h1>Voorbeeld</h1>
<h2>Voorbeeld</h2>
<p>Dit is een voorbeeld</p>
</section>
```


✗
``` HTML
<section>
<h2>Voorbeeld</h2>
<h1>Voorbeeld</h1>
<p>Dit is een voorbeeld</p>
</section>
```


## Custom Properties


# Mobile First | Media Queries

Ik ben begonnen met de nav bar en de timeline section voor mobiele versie. Hierbij heb ik ook de styling ervoor gedaan. Daarna ben ik met breakpoints verder gaan werken naar grotere schermen. Hieronder staat er meer informatie:

Ik heb gebruik gemaakt van 3 breakpoints voor de `@media query`. Dit zijn:

``` CSS 

@media screen and (min-width: 565px)

```

**&**

``` CSS 

@media screen and (min-width: 890px) 

``` 

**&**

``` CSS

@media screen and (min-width: 1200px)

```

## Blog Timeline

Voor de timeline heb ik gekozen om alleen 1 breakpoint toe te passen. Dit komt omdat het op mobiele versie een verticale lijst is en bij de breakpoint veranderd naar een timeline zigzaggend van elkaar. Dit is dus hetzelfde voor tablet (medium) en laptop (large). Zo ziet het eruit in code:

``` CSS

@media screen and (min-width: 565px) {
  .timeline {
    margin: 100px auto;
  }

  .timeline::after {
    left: 50%;
  }

  .container {
    width: 50%;
    padding: 10px 50px;
  }

  .text-box {
    font-size: 15px;
  }

  .right-container {
    left: 50%;
  }

  .left-container img {
    left: -10px;
    right: -20px;
  }

  .right-container img {
    left: -20px;
  }

  .left-container-arrow {
    border-left: 15px solid var(--tertiaryColor);
    right: -15px;
  }

  .right-container-arrow {
    border-right: 15px solid var(--tertiaryColor);
    border-left: 0;
    left: -15px;
  }
}

```

## Modal

Ik heb voor de modal wel de 2 breakpoints gebruikt, waarbij de modal een verschillende grootte krijgt bij de verschillende schermen. 

``` CSS
@media screen and (min-width: 890px) {
  .modal {
    width: 550px;
  }
}

@media screen and (min-width: 1200px) {
  .modal {
    width: 650px;
  }
}
```

## H1

Tot slot heb ik voor de `h1` ook een `media query` gebruikt, om de font-size groter te maken:

``` CSS

@media screen and (min-width: 1200px) {
  h1 {
    font-size: 35px;
  }
}

```


# Interactie JavaScript

Voor de interactie op mijn pagina heb ik gekozen om een popup/modal te maken. Hierbij was mijn initiële idee om een 'Lees meer' button te maken bij elke blog en hierbij meer informatie te geven en ook aanbevelingen te geven voor hetzelfde onderwerp of iets dergelijks. Tijdens het bouwen van deze interactie realiseerde ik mij dat dit eigenlijk een overbodige stap is en een klik meer om de volledige blog te lezen. Uiteindelijk heb ik besloten om een 'Subscribe' knop te maken. Hierbij kan je dan een nieuwsletter of een reminder kregen wanneer er een nieuwe blog is geplaatst (1x per maand). Het ziet er uit als volgt: 

<p align="center">
<img width="1000" alt="Scherm­afbeelding 2024-01-20 om 18 56 22" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/1d899476-49c7-4d61-aace-b6fe1c162daf">
</p>
<p align="center">
<img width="1000" alt="Scherm­afbeelding 2024-01-20 om 18 57 58" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/5f922419-14c6-4d7a-a01a-409a9f136f31">
</p>

***

Zo ziet het eruit in code:

## HTML

``` HTML

<section class="popup">
        <article class="modal hidden">
          <div class="flex">
            <img src="assets/grrr.png" width="50px" height="50px" alt="user" />
            <button class="btn-close">⨉</button>
          </div>
          <div>
            <h3>Enjoyed the read?</h3>
            <p>
              Join our monthly newsletter for helpful tips and tricks and where
              we share our thoughts and experiments.
            </p>
          </div>

          <input type="email" id="email" placeholder="zainablfz@gmail.com" />
          <button class="btn">Submit</button>
        </article>
      </section>
      <div class="overlay hidden"></div>
```

## CSS

``` CSS
.popup {
  display: flex;
  justify-content: center;
}

.modal {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 0.4rem;
  width: 350px;
  padding: 1.3rem;
  min-height: 250px;
  position: absolute;
  top: 20%;
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 15px;
  z-index: 2;
}

.modal .flex {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.modal input {
  padding: 0.7rem 1rem;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 0.9em;
}

.modal p {
  font-size: 0.9rem;
  color: #777;
  margin: 0.4rem 0 0.2rem;
}

.btn {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.8rem 1.4rem;
  font-weight: 700;
  background-color: black;
  color: white;
  border-radius: 6.25rem;
  text-align: center;
  font-size: 1em;
  cursor: pointer;
}

.btn-open {
  bottom: 150px;
  background-color: var(--tertiaryColor);
  color: var(--black);
}

.btn-close {
  transform: translate(10px, -20px);
  padding: 0.5rem 0.7rem;
  background: #eee;
  border-radius: 50%;
  cursor: pointer;
}

.overlay {
  position: fixed;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(3px);
  z-index: 1;
}

.hidden {
  display: none;
}

```

## JavaScript

Ik heb gebruik gemaakt van het 3 stappenplan van JavaScript om een modal te voorschijn te laten komen wanneer je op de 'subscribe' button klikt. 

``` JS

document.addEventListener('DOMContentLoaded', function () {
  const modal = document.querySelector(".modal");
  const overlay = document.querySelector(".overlay");
  const closeModalBtn = document.querySelector(".btn-close");

  const openModal = function () {
    modal.classList.remove("hidden");
    overlay.classList.remove("hidden");
  };

  const closeModal = function () {
    modal.classList.add("hidden");
    overlay.classList.add("hidden");
  };

  closeModalBtn.addEventListener("click", closeModal);

   overlay.addEventListener("click", closeModal);

  const openModalBtns = document.querySelectorAll(".btn-open");
  openModalBtns.forEach(function (btn) {
    btn.addEventListener("click", openModal);
  });
});

```

## Feedback & Feedforward | Progressive Disclosure

Ik heb voor mijn interactie een aantal principes toegepast. Namelijk feedback, feedforward en progressive disclosure. Dit heb ik gedaan door in de input type email required te zetten, zodat de gebruiker een geldige e-mail moet zetten om op submit te drukken. Hier krijgt de input field een rode omlijning zodat de gebruiker te weten krijgt dat dit incorrect is. 

<img width="600" alt="Scherm­afbeelding 2024-01-24 om 21 12 52" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/e6cba602-e82e-4f37-8536-ee3b253f1673">

***

Wanneer er wel een geldige e-mail is ingevoerd, komt er een andere modal tevoorschijn met dat het je e-mail bevestigd is en met succes bent aangemeld voor de maandelijkse nieuwsbrief.



<img width="600" alt="Scherm­afbeelding 2024-01-25 om 16 56 27" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/038a5dd5-5c86-43e9-b6b1-ac316036dc58">



# Feedback (issues) verwerken
## Code/design review (12/01)
Bij de eerst code & design review van deze sprint heb ik een aantal issues ingeschoten gekregen van medestudenten en een docent. Deze heb ik verwerkt in mijn code en een geclosed met een comment. 

**#10 Divs vervangen door waardevollere elementen**

Als feedback van Joost heb ik op mijn HTML en `@media query` code als feedback gekregen dat ik een prima eerste opzet heb. Echter zijn er een aantal verbeterpunten, namelijk: 

* Divs vervangen door waardevollere elementen
* Alle content in HTML
* Voor mobile first strategie niet nodig om een media query voor mobiel toe te voegen.

Zo zag mijn code er eerst uit:
``` HTML
 <div class="row">
        <div class="opties-col">
          <h2>How to import big spreadsheet</h2>
          <p>
            Tips for importing big spreadsheets into a MySQL database
          </p>
        </div>
        <div class="opties-col">
          <h2>Embracing accessibility as a team effort</h2>
          <p>
            Let's shift to the left.
          </p>
        </div>
        <div class="opties-col">
          <h2>Using new pseudo-class selectors in 2023</h2>
          <p>
            Some thoughts on the :is() :has() and :where() pseudo-class selectors.
          </p>
        </div>
      </div>
```

``` CSS
@media (min-width: 375px) {
  .row {
    flex-direction: column;
    align-items: center;
  }

  .opties-col {
    flex-basis: 100%;
    margin-bottom: 1em;
  }
}

```


Ik heb hierna mijn code veranderd en de feedback verwerkt, ik heb dit zo aangepakt:

### Divs vervangen door waardevollere elementen:

``` HTML
<section class="timeline">
        <article class="container left-container">
          <img src="assets/logo 2.png" />
          <div class="text-box">
            <h2>Titel blog</h2>
            <small> 14 maart 2023</small>
            <p>
              Kleine beschrijving blog hallo dit is tekst om het even te vullen
              en ik weet niet wat ik moet typen maar zo kan ik het ook vullen
              hihi oke nu even wat meer want wil de volgende regel hebben en
              zien oke doei
            </p>
            <span class="left-container-arrow"></span>
          </div>
        </article>

        <article class="container right-container">
          <img src="assets/logo 2.png" />
          <div class="text-box">
            <h2>Titel blog</h2>
            <small> 14 maart 2023</small>
            <p>
              Kleine beschrijving blog hallo dit is tekst om het even te vullen
              en ik weet niet wat ik moet typen maar zo kan ik het ook vullen
              hihi oke nu even wat meer want wil de volgende regel hebben en
              zien oke doei
            </p>
            <span class="right-container-arrow"></span>
          </div>
        </article>
```

### Voor mobile first strategie niet nodig om een media query voor mobiel toe te voegen.

 **Voor de timeline**:

``` CSS

@media screen and (min-width: 565px) {
  .timeline {
    margin: 100px auto;
  }

  .timeline::after {
    left: 50%;
  }

  .container {
    width: 50%;
    padding: 10px 50px;
  }

  .text-box {
    font-size: 15px;
  }

  .right-container {
    left: 50%;
  }

  .left-container img {
    left: -10px;
    right: -20px;
  }

  .right-container img {
    left: -20px;
  }

  .left-container-arrow {
    border-left: 15px solid var(--tertiaryColor);
    right: -15px;
  }

  .right-container-arrow {
    border-right: 15px solid var(--tertiaryColor);
    border-left: 0;
    left: -15px;
  }
}
```

***

### **Voor de modal:**

``` CSS
@media screen and (min-width: 890px) {
  .modal {
    width: 550px;
  }
}

@media screen and (min-width: 1200px) {
  .modal {
    width: 650px;
  }
}
```

***

###  Nette HTML code schrijven | Refactoring

Ik heb 2 issues ingeschoten gekregen over de netheid van mijn HTML code. 


### Issue #1 van Seijno


<p align="center">
<img width="600" alt="Scherm­afbeelding 2024-01-23 om 16 47 36" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/4d07639a-216a-4f01-ad0c-071720bd2659">
</p>


### Issue #4 van Lemuel

<p align="center">
<img width="600" alt="Scherm­afbeelding 2024-01-23 om 16 49 54" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/240a0376-1675-4437-9bcb-71abfab57042">

Ik heb mijn code overzichtelijker gemaakt door elke article te scheiden van elkaar om zo het overzicht te behouden. 

``` HTML

<section class="timeline">
        <article class="container left-container">
          <img src="assets/logo 2.png" />
          <div class="text-box">
            <h2>Titel blog</h2>
            <small> 14 maart 2023</small>
            <p>
              Kleine beschrijving blog hallo dit is tekst om het even te vullen
              en ik weet niet wat ik moet typen maar zo kan ik het ook vullen
              hihi oke nu even wat meer want wil de volgende regel hebben en
              zien oke doei
            </p>
            <span class="left-container-arrow"></span>
          </div>
        </article>

        <article class="container right-container">
          <img src="assets/logo 2.png" />
          <div class="text-box">
            <h2>Titel blog</h2>
            <small> 14 maart 2023</small>
            <p>
              Kleine beschrijving blog hallo dit is tekst om het even te vullen
              en ik weet niet wat ik moet typen maar zo kan ik het ook vullen
              hihi oke nu even wat meer want wil de volgende regel hebben en
              zien oke doei
            </p>
            <span class="right-container-arrow"></span>
          </div>
        </article>
```


## Code review (19/01)

Bij de code review heb ik een aantal issues ingeschoten gekregen over mijn HTML code. Na deze review ben ik aan de slag gegaan met dit te verwerken in mijn code. 

**#11 HTML Validator: bad value for width & height**

Uit de HTML Validator is het volgende eruit gekomen, namelijk dat deze waarde hier niet goed is: 


<img width="800" alt="Scherm­afbeelding 2024-01-22 om 11 40 04" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/2378d5e2-387f-45d1-b9e8-6b9ecacf00a8">



Dit is een issue die best snel te verwerken is. Ik moest simpelweg alleen de de 'px' weghalen, omdat het daar niet hoort. Dit gaat om de image die ik heb gebruikt in de modal om het kleiner te maken. Het gaat om de volgende regel code: 

``` HTML
<img src="assets/grrr.png" width="50px" height="50px" alt="logo" />

```

Ik heb dit verwijderd en vervolgens een commit gedaan, waar ik heb gerefereerd naar de issue. 

https://github.com/zainablfz/the-startup-responsive-interactieve-website/commit/467d644ef2c2491af60e93804b8c7d586745a100

**Verwerking van de feedback**

Na het verwerken is dit het uiteindelijke resultaat:
```
<img src="assets/grrr.png" width="50" height="50" alt="logo" />
```

***

**#12 HTML Validator: Section heeft geen heading**


<img width="800" alt="Scherm­afbeelding 2024-01-23 om 23 04 28" src="https://github.com/zainablfz/the-startup-responsive-interactieve-website/assets/144009548/1f4810fa-78a4-454f-9f4a-1f941c055172">


Uit de HTML Validator is er ook uitgekomen dat er geen headings in de sections zijn. Hier had Joost ook nog een opmerking over en dat er geen `h1` is in mijn website. Deze moet ik nog even toevoegen. Hij had mij ook vermeld dat je een heading wel in je HTML wil zetten, maar zich niet tonen (aan de gebruikers die kunnen zien). Hiervoor heeft hij mij deze bron gegeven en heb deze ook gebruikt bij het implementeren van de headings bij de section. Ook heb ik bij de issue gekregen een bron gekregen die ik eventueel kan gebruiken. 

* https://www.a11yproject.com/posts/how-to-hide-content/
* https://developer.mozilla.org/en-US/docs/Web/HTML/Element/section#using_a_section_without_a_heading


Tijdens de user test is er ook uitgekomen dat het onduidelijk was dat het om blogs ging. Hierdoor heb ik een `h1` gemaakt met de zin die al op de originele website stond. 

`Gebruiker 3 (tweedejaars)`: Ik zag een tijdlijn met cards en informatie erin. Het was eerst niet duidelijk dat het over blogs ging. Misschien dat je erboven iets kan schrijven van 'blogs' of iets dergelijks. De subscribe knop was goed te vinden en de interactie werkt goed. Alleen de submit button werkt nog niet. Hierbij kan je nog een popup maken met dat het gelukt is om aan te melden voor de nieuwsbrief.

Ik heb dit toegevoegd en vervolgens een commit gedaan, waar ik heb gerefereerd naar de issue.

* https://github.com/zainablfz/the-startup-responsive-interactieve-website/commit/3cb1447a1258462cb7f72184ec7a0bf0408aebd4
* https://github.com/zainablfz/the-startup-responsive-interactieve-website/commit/007f5c588dd9056b2f24ddb976c56f2c41a8d085

**Verwerking van feedback**

Ik heb een `h1` toegevoegd:

``` HTML
     <h1>
        Hi! We're GRRR, a creative digital agency based in Amsterdam. Welcome to
        our tech blog.
      </h1>
```

Bovendien heb ik in de section een h2 toegevoegd, maar dit niet laten tonen voor mensen die kunnen zien. Dit betekent dat dit wel voor de screenreader voorgelezen wordt (a11y project). 

Dit heb ik zo gedaan:

HTML 

``` HTML
<h2 class="visually-hidden">Timeline</h2>
```

CSS

``` CSS 

.visually-hidden {
  clip: rect(0 0 0 0);
  clip-path: inset(50%);
  height: 1px;
  overflow: hidden;
  position: absolute;
  white-space: nowrap;
  width: 1px;
}
```

***

Ik heb opgezocht wat sommige properties betekenen, aangezien ik niet bekend ben met een aantal, uitleg hiervan: 

**clip: rect(0 0 0 0)**; Deze regel stelt in feite de clip-afmetingen van een element in op een rechthoek met nul breedte en nul hoogte. Dit betekent dat het hele element wordt 'uitgeknipt' en niet wordt weergegeven op de pagina. Het equivalent van deze regel zonder de clip-path-regel zou zijn om het element te verbergen.

**clip-path: inset(50%)**; Deze regel stelt de uitsparing (clip-path) van het element in als een rechthoekige vorm met 50% inset op alle zijden. Met andere woorden, het maakt een rechthoek die het element in het midden van elk zijvlak met 50% van de grootte van het element plaatst. Het effect hiervan is dat het element wordt getoond als een perfect vierkant dat in het midden van het oorspronkelijke element wordt geplaatst, omdat het 50% van de breedte en 50% van de hoogte afsnijdt.

**white-space: nowrap**; wordt gebruikt om aan te geven dat de witruimte binnen een element niet moet worden afgebroken (geen regeleinden toegestaan). Met andere woorden, de tekst of inhoud binnen het element moet op dezelfde regel blijven en niet naar een nieuwe regel gaan, zelfs als de beschikbare breedte van het element niet voldoende is.


