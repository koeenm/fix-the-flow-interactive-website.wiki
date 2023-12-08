## Inleiding

Ik heb er voor gekozen de website die we al hadden opnieuw, maar wel na te bouwen. Bij de font-family heb ik ook fallbacks ingesteld, voor het geval de browser niet de geimporteerde lettertype ondersteunt.

## Custom properties

In de root zet ik properties voor de kleuren en mijn lettertype. 

``` CSS
:root {
    --primary-color: #46aa64;
    --secondary-color: #0a3250;
    --tertiaire-color: #ffffff;
    --main-font: "AvantGardeGothicMedium", arial, Helvetica, sans-serif;
  }
```

Ik maak een pop-up voor het stappenplan. En om het stappenplan vorm te laten geven zoals het in mijn wireflow staat, gebruik in een grid layout. Ook nest ik al mijn css, zodat je makkelijk hele stukken css weg kan klikken.

Hier is te zien hoe mijn stappenplan pop-up kaart in elkaar zit, en een deel van mijn css nesting.

``` CSS
.step-guide {
    margin: 25vh auto;
    width: 75vw;
    height: 60vh;
    border: 0.15em solid black;

    opacity: 1;
    transition-duration: 0.3s;

    grid-template-areas: 
    "linksboven . rechtsboven"
    ". midden rechtsmidden"
    ". middenonder.";
    grid-template-columns: 10vw 55vw 10vw;
    grid-template-rows: 10vh 40vh 10vh;
    align-items: center;
    text-align: center;

    overflow: hidden;

    h2 {
        grid-area: linksboven;
    }

    .close {
        grid-area: rechtsboven;
    }
```

## Javascript

Om de pop-up te laten zien heb ik voor het eerst javascript gebruikt.

Als eerste heb ik variabelen gelinkt met delen uit mijn html:

``` JS
const helpBtn = document.getElementById('help-button');
const closeBtn = document.getElementById('close');
```

Daarna heb ik een EventListener toegevoegd met een click functie:

``` JS
helpBtn.addEventListener("click", function() {
    step1.showModal();
});

closeBtn.addEventListener("click", function() {
    step1.close();
});
```

Dit zorgt ervoor dat wanneer je op de hulp knop klikt, het stappenplan zich opent en wanneer je op de sluit knop klikt het stappenplan zich weer sluit.

Ik ga meerdere stappen toevoegen dus heb ik 'step1' staan. Je kan nu al naar stap 2 toe gaan, maar dan werkt de sluit knop niet meer, en dan word de achtergrond ofwel 'backdrop' twee keer toegepast. Dus de achtergrond word dan twee keer zo donker.

``` CSS
::backdrop {
    background-color: black;
    opacity: 0.5;
```

Om een specifieke id te linken met de javascript gebruikt je document.getElementById, dit zorgt ervoor dat je op een id focust. Anders gebruik je bijvoorbeeld querySelector, maar dan gebruik je een button. Wat dan betekent dat je elke button op de pagina dezelfde functie geeft.

Ook maak ik gebruik van een Dialog. Ik heb een tijd terug het hier al met Dorien over gehad, en nu kon ik het eindelijk toepassen. Ik heb nog even samen met Dorien gezeten over hoe je precies de 'Modal' ofwel de Dialog kon tonen en weer weg kon laten. 

Om te starten met javascript heb ik gebruik gemaakt van de [css-tricks website](https://css-tricks.com/video-screencasts/150-hey-designers-know-one-thing-javascript-recommend/), dit was een guide voor complete beginners die net met javascript beginnen, al had ik een aantal andere dingen nodig dan de dingen die hier uiteindelijk werden beschreven begreep ik hierdoor wel de 'structuur' van hoe het javascript er ongeveer uit zou moeten komen te zien.

Dit doe je door 
``` JS
showModal();
```
en
``` JS
close();
```

Dit is anders dan normaal, aangezien je normaal gewoon 
``` JS
Add 
```
en
``` JS
Remove 
```
kan gebruiken.



