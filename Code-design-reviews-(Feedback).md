## The roast of..

Tijdens de design critique hebben we tips en tops gekregen op basis van de 10 principles for good design van Dieter Rams.
we kregen feedback op:
* **Good design makes a product understandable**
It clarifies the products structure. 
Better still, it can make the product talk. At best, it is self-explanatory. 
*  **Good design is as little design as possible** Less, but better - because it concentrates on the essential aspects, and the products are not burdened with non-essentials. Back to purity, back to simplicity.

### Feedback (tip en tops)
### 1

> Youssra

Tijdens de review heb ik wat feedback gekregen die ik ga mee nemen tijdens het bouwen van het project.

<img src="https://github.com/TimOosterveer/buurtcampus_oost/assets/112857270/8735f92f-d81b-4314-89a5-f1b7e32b6e11" width="40%">


***

### 2

> Badr

Ik had wat feedback gekregen van berat&robin over mijn **detailpage** design, zie je hieronder: 

<img src="https://github.com/TimOosterveer/buurtcampus_oost/assets/112857932/c9c7e55a-9d4a-4aac-a958-097604bf2658" width="40%">

**_- Feedback_**


***

### 3

Ik ontving feedback van Krijn over mijn code. Het lijkt erop dat de huidige accordion die ik heb gemaakt niet de beste keuze is voor het bouwen van mijn detailpagina. Er is een nieuw attribuut geïntroduceerd dat eigenlijk een accordion representeert. Hier is mijn oorspronkelijke code:

- Mijn huidige code
```html
<input type="radio" name="accordion" id="second" />
<label for="second">Voeding</label>
<div class="content">
    <p>{data.stekje.voeding}</p>
</div>

```

- En hier is het nieuwe attribuut:
```html
<details name="stekje-details">
    <summary>Voeding</summary>
    {data.stekje.voeding}
</details>
```


In deze nieuwe versie maak ik gebruik van het details element om de informatie weer te geven. De tekst tussen de <summary> tags wordt getoond als de zichtbare titel van de accordion. Wanneer de gebruiker deze titel aanklikt, wordt de informatie binnen het details element weergegeven. In dit geval wordt de voedingsinformatie van data.stekje.voeding getoond. Deze aanpassing maakt mijn code semantischer en toegankelijker, wat een verbetering is ten opzichte van de oorspronkelijke accordion-implementatie.

<br>

Helaas heb ik nog geen tijd gehad om deze wijzigingen op mijn website door te voeren. Ik was druk met andere taken en leertaken. Maar ik begrijp dat deze aanpassingen belangrijk zijn en ik zal ze zeker maken zodra ik weer aan de plantswap website werk.

