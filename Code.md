Om te beginnen moest ik de data uit de API ophalen, dit deed ik met deze code:
~~~js
d3.json("https://pokeapi.co/api/v2/berry/").then((json) => {
  data = json;

  getUrls([], [], data.results);
});

function getUrls(berries, urls, data) {
  // Haalt alle berries op bij nummer.
  berries = Object.keys(data);
  // Haalt per berry de url naar detail pagina op.
  berries.map(function (berry) {
    urls.push(data[berry].url);
  });
  // Geeft urls mee aan getBerryData en roept hem aan.
  allData(urls);
}

function allData(new_data) {
  let array = [];
  //update the scales
  new_data.map(function (url) {
    array.push(
      d3.json(url).then((json) => {
        data = json;
        return data;
      })
    );
  });
  Promise.all(array).then((allData) => {
    data = allData;
    addButton(data);
  });
}

~~~
Eerst haal ik de data op van de API, hieruit krijg ik een array met berrynamen en de URL's naar de detailpagina's per berry. Vervolgens gebruik ik getUrls() om alle URL's op te halen uit die array en deze in een aparte array te zetten. Deze array geeft ik mee aan allData(), die per URL alle data van elke berry ophaalt.

~~~js
function addButton(data, buttons) {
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
  RadarChart.draw("#chart", data);
}
~~~

Na alle data op te hebben gehaald, maak ik hier per berry een radiobutton aan met de bijpassende berry png. De ID van de berries is de ID die ze uit de dataset meekrijgen -1. Dit heb ik zo gedaan zodat ik dit getal kan gebruiken om de berries uit de array te halen.

~~~js
let RadarChart = {
  draw: function (id, d, options) {
    // Maakt een lijst van eigenschappen aan voor de chart om later gemakkelijk aanpassingen te maken.
    let cfg = {
      radius: 5,
      w: 250,
      h: 250,
      factor: 1,
      factorLegend: 0.85,
      levels: 4,
      maxValue: 20,
      radians: 2 * Math.PI,
      opacityArea: 0.3,
      ToRight: 5,
      TranslateX: 80,
      TranslateY: 30,
      ExtraWidthX: 165,
      ExtraWidthY: 70,
      color: d3.scaleOrdinal().range(["#87de16"]),
    };

    // Wat letiabelen voor de aankomende functies.
    allAxis = ["spicy", "dry", "sweet", "bitter", "sour"];
    let total = allAxis.length;
    let radius = cfg.factor * Math.min(cfg.w / 2, cfg.h / 2);
    d3.select(id).select("svg").remove();

    let g = d3
      .select(id)
      .append("svg")
      .attr("width", cfg.w + cfg.ExtraWidthX)
      .attr("height", cfg.h + cfg.ExtraWidthY)
      .append("g")
      .attr(
        "transform",
        "translate(" + cfg.TranslateX + "," + cfg.TranslateY + ")"
      );
~~~
  
Verder maak ik nog wat standaard objecten aan om de chart mee te maken. Het cfg object is bedoeld om makkelijk aanpassingen te maken aan de grafiek nadat je het hebt gemaakt. Stel je wilt hem toch wat kleiner maken of je wilt dat er maar 3 6-hoeken in staan in plaats van 4, dan kun je dat hier makkelijk aanpassen.

~~~js
  // Maakt de vijfhoeken aan en positioneert ze in elkaar.
    for (let j = 0; j < cfg.levels; j++) {
      let levelFactor = cfg.factor * radius * ((j + 1) / cfg.levels);
      g.selectAll(".levels")
        .data(allAxis)
        .enter()
        .append("svg:line")
        // maakt 1 voor 1 de lijnen van de zeshoeken aan.
        .attr("x1", function (d, i) {
          return (
            levelFactor * (1 - cfg.factor * Math.sin((i * cfg.radians) / total))
          );
        })
        .attr("y1", function (d, i) {
          return (
            levelFactor * (1 - cfg.factor * Math.cos((i * cfg.radians) / total))
          );
        })
        .attr("x2", function (d, i) {
          return (
            levelFactor *
            (1 - cfg.factor * Math.sin(((i + 1) * cfg.radians) / total))
          );
        })
        .attr("y2", function (d, i) {
          return (
            levelFactor *
            (1 - cfg.factor * Math.cos(((i + 1) * cfg.radians) / total))
          );
        })
        .attr("class", "line")
        .style("stroke", "#5f8e0c")
        .style("stroke-opacity", "0.7")
        .style("stroke-width", "1.5px")
        .attr(
          "transform",
          "translate(" +
            (cfg.w / 2 - levelFactor) +
            ", " +
            (cfg.h / 2 - levelFactor) +
            ")"
        );
    }
    series = 0;

~~~

De functies zijn best lang i.v.m. de hoeveelheid berekeningen die gemaakt worden. Deze loop maakt per axis, dus 5x, 4 lijnen aan en positioneert deze zodat het vijfhoeken worden. De hoeveelheid lijnen hangt af van de hoeveelheid levels er in het cfg object zijn aangemaakt.

~~~js
 // Maakt groepen aan voor de axis lijnen
    let axis = g
      .selectAll(".axis")
      .data(allAxis)
      .enter()
      .append("g")
      .attr("class", "axis");

    //Maakt de axis lijnen aan.
    axis
      .append("line")
      .attr("x1", cfg.w / 2)
      .attr("y1", cfg.h / 2)
      .attr("x2", function (d, i) {
        return (
          (cfg.w / 2) * (1 - cfg.factor * Math.sin((i * cfg.radians) / total))
        );
      })
      .attr("y2", function (d, i) {
        return (
          (cfg.h / 2) * (1 - cfg.factor * Math.cos((i * cfg.radians) / total))
        );
      })
      .attr("class", "line")
      .style("stroke", "#5f8e0c")
      .style("stroke-width", "2px");
~~~

Deze code maakt eerst een nieuwe groep aan voor de axis lijnen. Vervolgens maakt hij de lijnen aan en berekent hij de positie hiervan. Dit zijn de lijnen die vanuit het midden van de chart lopen, dus de 'spin' van de chart. Daarna pas ik dezelfde code toe om de labels op de hoeken van de chart te positioneren.

~~~js
 function loadData(berry, tooltip) {
      // Delete huidige data in de chart.
      d3.selectAll(".poly").remove();
      // Haalt de id op van de geselecteerde radiobutton.
      berry = document.querySelector('input[type="radio"]:checked').id;
      dataValues = [];
      potencyData = [];
      potencyData.push(d[berry].flavors);
      // Loopt door de potencies heen en zet deze om naar coordinaten op de chart.
      potencyData.forEach(function (y, x) {
        g.selectAll(".nodes").data(y, (j, i) => {
          dataValues.push([
            (cfg.w / 2) *
              (1 -
                (parseFloat(Math.max(j.potency + 5, 0)) / cfg.maxValue) *
                  cfg.factor *
                  Math.sin((i * cfg.radians) / total)),
            (cfg.h / 2) *
              (1 -
                (parseFloat(Math.max(j.potency + 5, 0)) / cfg.maxValue) *
                  cfg.factor *
                  Math.cos((i * cfg.radians) / total)),
          ]);
        });
      });
~~~

Deze functie laadt de data in de chart. Het eerste dat gebeurt is echter dat de data wordt verwijderd, dit is om te voorkomen dat de data overlapt. Vervolgens haalt hij voor de geselecteerde berry, per smaak, de potency op. Deze potency wordt dan omgerekend naar coordinaten en opgeslagen in een array.

~~~js
 // Gebruikt de coordinaten om de radar op de chart te zetten.
      g.selectAll(".area")
        .data([dataValues])
        .join(function (enter) {
          return (
            enter
              .append("polygon")
              .attr("class", "radar-chart-serie" + series + " poly")
              .style("stroke-width", "1.5px")
              .style("stroke", cfg.color(series))
              .attr("points", function (d) {
                let str = "";
                for (let pti = 0; pti < d.length; pti++) {
                  str = str + d[pti] + "," + d[pti] + " ";
                }
                return str;
              })
              .style("fill", function (_, _) {
                return cfg.color(series);
              })
              .style("fill-opacity", cfg.opacityArea)

              // Animatie als je over de radar hovert.
              .on("mouseover", function (d) {
                z = "polygon." + d3.select(this).attr("class");
                g.selectAll("polygon")
                  .transition(200)
                  .style("fill-opacity", 0.1);
                g.selectAll(z).transition(200).style("fill-opacity", 0.7);
              })
              .on("mouseout", function () {
                g.selectAll("polygon")
                  .transition(200)
                  .style("fill-opacity", cfg.opacityArea);
              })
          );
        });

~~~

Hier worden de coordinaten gebruikt om op de chart te zetten. Dit wordt hierna herhaalt om de cirkels op de hoeken te zetten. Deze cirkels hebben een mouseover event die de tooltip laat zien met de potency per smaak.

~~~js
// Laadt overige data in in de browser.
    function textData(berry) {
      berry = document.querySelector('input[type="radio"]:checked').id;
      document.querySelector("h1").innerHTML = d[berry].name;
      document.getElementById("firmness").innerHTML = d[berry].firmness.name;
      document.getElementById("growth").innerHTML = d[berry].growth_time;
      document.getElementById("harvest").innerHTML = d[berry].max_harvest;
      document.getElementById("size").innerHTML = d[berry].size;
      document.getElementById("smoothness").innerHTML = d[berry].smoothness;
      document.getElementById("dryness").innerHTML = d[berry].soil_dryness;
    }
    // Voegt event listeners toe aan de radiobuttons.
    const buttons = document.querySelectorAll("input");
    for (const button of buttons) {
      button.addEventListener("click", loadData);
      button.addEventListener("click", textData);
    }
~~~

Hier laadt ik de overige data van de geselecteerde berry in de browser. Vervolgens maak ik een object met alle inputs en geef ik deze event listeners. Elke keer als er op een input wordt geklikt, dan wordt de data in de chart en de overige data opnieuw geladen voor de nieuwe berry.