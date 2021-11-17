De code voor deze chart is helemaal gebouwd op objecten. Ik moet de radiobuttons nog verbinden aan de chart, zodat de data update op het moment dat je op een radiobutton klikt. Ik ga echter eerst alle code in functies omzetten, omdat het zo makkelijker is om te verbinden. Om te beginnen met dit gedeelte: 
~~~js
var RadarChart = {
  draw: function (id, d, options) {
    console.log(options);
    var cfg = {
      radius: 5,
      w: 300,
      h: 300,
      factor: 1,
      factorLegend: 0.85,
      levels: 5,
      maxValue: 25,
      radians: 2 * Math.PI,
      opacityArea: 0.3,
      ToRight: 5,
      TranslateX: 80,
      TranslateY: 30,
      ExtraWidthX: 200,
      ExtraWidthY: 100,
      color: d3.scaleOrdinal().range(["#87de16", "#CA0D59"]),
    };

    if ("undefined" !== typeof options) {
      for (var i in options) {
        if ("undefined" !== typeof options[i]) {
          cfg[i] = options[i];
        }
      }
    }

    allAxis = ["spicy", "dry", "sweet", "bitter", "sour"];
    var total = allAxis.length;
    var radius = cfg.factor * Math.min(cfg.w / 2, cfg.h / 2);
    var Format = d3.format("%");
    d3.select(id).select("svg").remove();

    var g = d3
      .select(id)
      .append("svg")
      .attr("width", cfg.w + cfg.ExtraWidthX)
      .attr("height", cfg.h + cfg.ExtraWidthY)
      .append("g")
      .attr(
        "transform",
        "translate(" + cfg.TranslateX + "," + cfg.TranslateY + ")"
      );

    var tooltip;
~~~
Terwijl ik mijn data in deze chart zette, merkte ik dat er veel overbodige code in stond. Bijvoorbeeld objecten die niet werden gebruikt en functies die elkaar overschreven en geen verschil maken. Ik denk dat dit te maken heeft met het feit dat ik geen filterknop heb, aangezien deze chart gemaakt was om meerdere radars in één chart te zetten en ik er maar één heb. Vandaar kan ik veel code weghalen.  
Het cfg object is een global object, dus deze zal ik in een aparte functie zetten.

De `if()` statements kan ik weglaten, aangezien dit de cfg waarden overschrijft met de options, wat bij mij dus niet van toepassing is.  
De objecten daaronder kan ik allemaal in de functie zetten waar ze worden gebruikt, als parameters.