# Dag 6 (15 november)
Ik ben vandaag verder gegaan met mijn data in de radar chart zetten. Om te beginnen met de labels veranderen naar de vijf smaken uit de dataset.  
Ik wilde dit dynamisch ophalen uit de dataset, maar dit lukte niet en ik kwam tot de conclusie dat het makkelijker en korter zou zijn om gewoon met `["spicy", "dry", "sweet", "bitter", "sour"]` de labels statisch mee te geven. Deze labels worden namelijk niet aangepast, dus dit is de betere optie.

Verder heb ik geprobeerd de datapunten in de chart te zetten, maar hierbij liep ik vast. 
~~~js
    const berry = 1; // document.querySelector('radio').value;
    dataValues = [];
    d[berry].flavors.forEach(function (y, x) {
      g.selectAll(".nodes");
      console.log("Hey").data(y, (j, i) => {
        console.log("hey");
        dataValues.push([
          (cfg.w / 2) *
            (1 -
              (parseFloat(Math.max(j.potency, 0)) / cfg.maxValue) *
                cfg.factor *
                Math.sin((i * cfg.radians) / total)),
          (cfg.h / 2) *
            (1 -
              (parseFloat(Math.max(j.potency, 0)) / cfg.maxValue) *
                cfg.factor *
                Math.cos((i * cfg.radians) / total)),
        ]);
      });
      dataValues.push(dataValues[0]);
      // console.log(dataValues);
    });
~~~
Deze forEach loop haalt de potency van elke smaak op en <del>gebruikt magie</del> rekent deze om naar coordinaten om een punt op de chart te zetten. Maar om redenen die voor mij onduidelijk zijn, wordt de hele `push()` genegeerd en skipt hij meteen naar de `dataValues.push(dataValues[0])`.  
Ik heb meerdere oplossingen geprobeerd, ik heb exact de originele code overgenomen, maar hij bleef de `push()` overslaan. Omdat ik hier niet uit kon komen ben ik maar verder gegaan met het design van de pagina.  

<img src="https://github.com/MaylinnK/Frontend-Data/blob/main/afbeeldingen/design.gif?raw=true" width="700px" >

De afbeeldingen komen van Serebii.net, aangezien deze niet in de database stonden.
De knoppen zijn ingeladen met JavaScript, ik heb door alle berries gelooped, de namen opgehaald en de afbeeldingen eraan gekoppeld. Ik wil de achtergrond ook als svg inladen zodat ik ze een andere kleur kan geven met hover of als ze geselecteerd zijn, maar dit is nog niet gelukt. Dit is de code die ik heb gebruik voor het inladen van de knoppen.
~~~js
// Voegt een label en button toe voor elke berry berry
function addButton(data) {
  data.map((berry) => {
    const radioButton = document.createElement("input");
    radioButton.type = "radio";
    radioButton.name = "berry";
    radioButton.id = berry.id - 1;
    radioButton.value = berry.name;

    const label = document.createElement("label");
    label.htmlFor = berry.id - 1;

    const description = document.createTextNode(berry.name);
    label.appendChild(description);

    const img = document.createElement("img");
    img.src = "./afbeeldingen/" + berry.name + ".png";

    const svg = document.createElement("svg");


    const parent = document.querySelector("nav");
    parent.appendChild(radioButton);
    parent.appendChild(label);
    label.appendChild(img);
  });
  // document.querySelectorAll('radio').addEventListener("click", RadarChart);
}
~~~  
De eventlistener aan het einde werkt nog niet, deze ga ik gebruiken om de grafiek data te updaten als er een berry wordt aangeklikt, dus hiervoor moet de grafiek eerst werken.

# Dag 7 (16 november)
Vandaag ben ik naar school gegaan met het plan om vragen te stellen, maar ik had even gemist dat er geen docenten op school zouden zijn. Wel is er gezegd dat we een peer review moeten doen, dus die heb ik gedaan met Txai en Jordy. Ik heb niet veel feedback gehad op mijn code, maar wel hulp met debuggen. Jordy zei dat het probleem met de `push()` waarschijnlijk ligt aan de data die wordt meegegeven. Ik heb dit nagecheckt en de originele code geeft een array met nummers mee, terwijl mijn code 5 aparte objecten meegeeft met nummers. Ik heb deze nummers in een array gepushed om te checken of dit het op zou lossen en dit werkte inderdaad. 

~~~js
const berry = 1; // document.querySelector('radio').value;
    dataValues = [];

    potencyData = []
    potencyData.push(d[berry].flavors)
    potencyData.forEach(function (y, x) {
      g.selectAll(".nodes")
      .data(y, (j, i) => {
        dataValues.push([
          (cfg.w / 2) *
            (1 -
              (parseFloat(Math.max(j.potency, 0)) / cfg.maxValue) *
                cfg.factor *
                Math.sin((i * cfg.radians) / total)),
          (cfg.h / 2) *
            (1 -
              (parseFloat(Math.max(j.potency, 0)) / cfg.maxValue) *
                cfg.factor *
                Math.cos((i * cfg.radians) / total)),
        ]);
      });
    });
~~~

De berekening geeft nu 5 coordinaten in een array. Ik heb nu wel een klein doemgevoel, omdat deze berekening is bedoelt voor een radar chart met 6 hoeken. De berekening neemt wel de `total` (axis labels) en `maxValue` mee, dus ik denk wel dat het moet werken.   
Dit was zo'n beetje alle feedback op mijn code, aangezien ik de chart nog niet aan de praat heb gekregen en alles nog in functies moet zetten. Wel heb ik wat voorbeelden gezien van Jordy over hoe ik mijn wiki layout kan maken.  
Hij raadde mij en Txai aan om op de wiki door de code te lopen en stap voor stap uit te leggen wat er gebeurt, vooral de punten die we moeilijk uit kunnen leggen.

# Dag 8 (17 november)
Ik heb vandaag de data in de chart kunnen verwerken. De data is nog niet in de browser aan te passen, maar dit is een kwestie van de link leggen tussen de radiobuttons en de code voor de grafiek. Verder ben ik begonnen aan de code omzetten in functies.. ik weet echter niet meer zeker of dit nog wel moet of niet, want dit is wel enorm veel werk en een goede manier om alles weer stuk te maken. 

**Update:**
Thuis heb ik verder gewerkt aan de grafiek en de visualisatie. Ik kan nu de data in de grafiek aanpassen met de radiobuttons. Daarbij laat de visualisatie nu ook wat extra informatie zien per berry.  
<img src="https://github.com/MaylinnK/Frontend-Data/blob/main/afbeeldingen/design2.PNG?raw=true" width="700px">  
-Helaas is het niet gelukt de code om te zetten in functies, of dit moet zal ik morgen zien. Ook heb ik een probleem waar de data niet geupdate wordt, maar toegevoegd. Er hoort maar 1 radar in de chart te staan, maar er staan er nu twee omdat ik er twee had aangeklikt. Dit is waarschijnlijk op te lossen met enter()/update()/exit(), dit heb ik ook opgezocht, maar ik snap dit niet goed genoeg om het toe te passen. Hier zal ik morgen hulp om vragen.  
-Verder moet ik ook nog de achtergronden van de radiobuttons als svg's inladen, zodat ik de achtergrondkleuren aan kan passen als de radiobutton geselecteerd is. Ik heb dit al geprobeerd, maar dit is niet gelukt en Google komt met een miljoen verschillende manieren met verschillende uitkomsten, dus dit zal ik morgen ook even navragen.

# Dag 9 (18 november)
Vandaag heb ik om hulp gevraagd met de twee bovenstaande problemen. De code hoeft niet tot zover als ik had gedacht in functies gezet te worden, als het maar duidelijk en overzichtelijk is wat er gebeurd. Het probleem met de overlappende data in de grafiek is ook opgelost met hulp van Vincent. Verder heb ik ook nog gevraagd over de SVG's van de knoppen, maar hier lijkt geen makkelijke oplossing voor te zijn.  
I.v.m. tijd kan ik de visualisatie helaas niet verder uitbreiden, ik had hier wel veel plannen voor, maar dit zal ik na de beoordeling moeten doen voor mijn portfolio.  
Ik heb vandaag ook de code nog schoongemaakt door alle console.logs, oude code en onrelevante code weg te halen, en uiteraard de documentatie uitgewerkt.