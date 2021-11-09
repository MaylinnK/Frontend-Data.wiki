Vandaag hebben we geëxperimenteerd met SVG's. Een SVG's zijn Scalable Vector Graphics.  
Als je bijvoorbeeld iets uit Illustrator exporteert als PNG, dan zie je de pixels van de afbeelding wanneer je hem vergroot. Een SVG heeft dit echter niet, je kunt hem zo groot en zo klein maken als je wilt, omdat een SVG meescaled.  
Daarbij heb je ook heb voordeel dat je een SVG in CSS kunt bewerken.

De opdracht van vandaag was om SVG's in HTML te maken en in CSS te bewerken om te kijken of we het goed begrepen. Ik heb al eerder met SVG's in CSS gewerkt tijdens mijn stage/werk, zoals letterkleuren in logo's aanpassen bij een bepaalde resolutie, dus ik wist al best veel over hoe dit werkt.  
Ik heb eerst met een rect element een rechthoek gemaakt die van kleur verandert als je er overheen hovered.  
![Alt Text](https://raw.githubusercontent.com/MaylinnK/Frontend-Data/main/afbeeldingen/rectangle%20gif.gif)

Dit ging wel makkelijk, dus heb ik ook een cirkel gemaakt die van grootte verandert:  
![Alt Text](https://raw.githubusercontent.com/MaylinnK/Frontend-Data/main/afbeeldingen/circle%20gif.gif)

En ook een hartje:  
![Alt Text](https://raw.githubusercontent.com/MaylinnK/Frontend-Data/main/afbeeldingen/heart%20gif.gif)

Als laatste opdracht moesten we een ingewikkeldere SVG aanpassen:  
![svg voorbeeld](https://github.com/MaylinnK/Frontend-Data/blob/main/afbeeldingen/svg.PNG?raw=true)

Deze SVG was helemaal zwart, ik heb hem ingekleur met `nth-of-type(2n+1)` en `nth-of-type(2n)`. De rode kleur komt van een hover op alle path's die de kleur naar rood verandert. Helaas kon ik hier geen .gif van maken i.v.m. een crashende conversion website.