# Dag 1 (8 november)
De eerste dag had ik verwacht aan de slag te gaan met D3, maar we zijn begonnen met uitleg over SVG's. Waar SVG's nuttig voor zijn en hoe je ze gebruikt. Ik heb hier al vaker mee gewerkt tijdens stage en tijdens mijn werk, zowel kleuren veranderen als lijnen weghalen in CSS, dus ik heb niet veel nieuws geleerd vandaag. Ik heb een beetje geëxperimenteerd met zelfgemaakte SVG's, maar ik heb dit niet afgekregen. (vroeg naar huis gegaan i.v.m. omstandigheden)  
[Resultaat](https://github.com/MaylinnK/Frontend-Data/wiki/SVG-experimenten)

# Dag 2 (9 november)
De tweede dag zijn we begonnen met D3. We hebben een bar chart tutorial gehad waar we onze dataset in moesten verwerken. Ik wist al van de vorige opdracht dat ik verder wilde werken met berries uit de PokéAPI. Ik had de code hiervoor ook al, dus deze bar chart opdracht leek mij wel makkelijk om te doen, tot ik mij realiseerde dat ik weer door alle linkjes zou moeten loopen en deze data in de scale moeten opslaan. Ik had een aantal async problemen tijdens het verwerken van mijn dataset in deze chart, maar toen ik erachter kwam dat ik dit probleem eerder heb gehad, wist ik het op te lossen met `Promise.all`.  
Verder merkte ik dat de code van de bar chart geen functional programming was, aangezien er een lijst aan objecten bovenaan stond. Ik was niet van plan om dit om te zetten, aangezien het alleen maar een tutorial opdracht was, maar ik heb uiteindelijk wel de update() functie op moeten splitsen omdat het te warrig was om mee te werken. Er staat nu een loadData() functie onder die ook nog best lang is, maar het werkt. Ik zal de code voor mijn uiteindelijke visualisatie wel in kortere functies schrijven.

Ik heb thuis nog even gewerkt aan het design van de visualisatie, aangezien ik over het algemeen niet erg goed ben in designen, vooral terwijl ik aan het coderen ben. Ik wilde het design van een Pokedex aanhouden, maar elk spel heeft weer een nieuw design hiervoor. Uiteindelijk heb ik gekozen voor het design van Pokemon Black/White.  
<img src="https://github.com/MaylinnK/Frontend-Data/blob/main/afbeeldingen/design.PNG?raw=true" width="500px">
<img src="https://github.com/MaylinnK/Frontend-Data/blob/main/afbeeldingen/pokedex.png" width="200px">

# Dag 3 (10 november)
Vandaag heb ik de documentatie verder uitgewerkt en het logboek bijgewerkt. Daarnaast heb ik een start gemaakt met de code voor de BerryDex van [deze website](http://bl.ocks.org/nbremer/21746a9668ffdf6d8242). Met deze code wil ik een spider graph/radar graph maken die de smaken van de berries aangeeft. De code is geschreven met object oriented programming, dus ik moet het allemaal omzetten in losse functies. Dit gaat nogal moeizaam omdat ik nog niet goed snap wat elke regel doet.  
Ik heb de eerste drie functies overgenomen uit de D3 opdracht met de bar chart, om de data op te halen uit de URL's. Tot nu toe heb ik deze code van de website om kunnen zetten in functies.
~~~js
var margin = {top: 100, right: 100, bottom: 100, left: 100},
	width = Math.min(700, window.innerWidth - 10) - margin.left - margin.right,
	height = Math.min(width, window.innerHeight - margin.top - margin.bottom - 20);
var color = d3.scale.ordinal()
	.range(["#EDC951","#CC333F","#00A0B0"]);
				
var radarChartOptions = {
	w: width,
	h: height,
	margin: margin,
	maxValue: 0.5,
	levels: 5,
	roundStrokes: true,
	color: color
};
//Call function to draw the Radar chart
RadarChart(".radarChart", data, radarChartOptions);
~~~
~~~js
function calcScales(margin, data) {
  (margin = { top: 100, right: 100, bottom: 100, left: 100 }),
    (width =
      Math.min(700, window.innerWidth - 10) - margin.left - margin.right),
    (height = Math.min(
      width,
      window.innerHeight - margin.top - margin.bottom - 20
    ));
  drawChart(width, height, margin, data);
}

function drawChart(width, height, margin, data, color, radarChartOptions) {
  color = d3.scale.ordinal().range(["#EDC951", "#CC333F", "#00A0B0"]);

  radarChartOptions = {
    w: width,
    h: height,
    margin: margin,
    maxValue: 0.5,
    levels: 5,
    roundStrokes: true,
    color: color,
  };
  //Call function to draw the Radar chart
  RadarChart(".radarChart", radarChartOptions, data);
}
~~~

De originele code is geschreven in twee verschillende .js bestanden, wat het nogal verwarrend maakt om over te nemen in één bestand.

# Dag 4 (11 november)
Vandaag ben ik verder gegaan met het omzetten van code in functies. Ik ben echter vastgelopen, omdat ik ten eerste de code niet begrijp, en ten tweede omdat de code in D3 V3 is geschreven en dit werkt dus niet in V7. Ik had daarom besloten om eerst de code te laten werken in V7 en dan pas alles om te zetten naar functies. Dit ging echter ook niet helemaal lekker, dus heeft Robert mij aangeraden om verder te zoeken naar code voor een nieuwere radar chart.  
Deze chart heb ik nu gevonden, bij deze chart stond een link naar een 'nieuwere' radar chart, maar dat was weer de V3 chart. 

De V4 chart werkt in V7 nadat ik de data request heb aangepast met een promise in plaats van een async functie. Ik ben nu bezig met het inladen van mijn data in deze chart, hier ga ik morgen mee verder. Als ik hiermee klaar ben, dan ga ik de code in kleinere functies opdelen.

# Dag 5 (12 november)
Ik heb vandaag geen werk kunnen doen.