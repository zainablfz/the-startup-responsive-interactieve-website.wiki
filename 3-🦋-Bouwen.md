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

## Font 

## Media Queries

## Blog Timeline

Voor de timeline heb ik gekozen om alleen 1 breakpoint/media query toe te passen. Dit komt omdat het op mobiele versie een verticale lijst is en bij de breakpoint veranderd naar een timeline zigzaggend van elkaar. Dit is dus hetzelfde voor tablet (medium) en laptop (large).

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

Ik heb voor de modal wel 2 breakpoints te gebruiken, waarbij de modal een verschillende grootte krijgt bij de verschillende schermen. 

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



# Interactie JavaScript