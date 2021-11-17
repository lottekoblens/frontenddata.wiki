## Research

### SVG

SVG staat voor Scalable Vector Graphics en is erg handig om te gebruiken. Elk onderdeel van een SVG kan namelijk worden aangepast en worden geanimeerd. Met bijvoorbeeld fill kan je de vulling van je svg bepalen, dus welke kleur dit bijvoorbeeld heeft. Als je een cirkel hebt als svg, dan geef je bijvoorbeeld een fill: red en een stroke: green. Dit betekent dat de cirkel rood is met een groene lijn aan de buitenkant. Ook kan je met een animatie dingen veranderen, dus je kan de fill van rood veranderen naar groen. 

### Scales

Schaalfuncties zijn JavaScript-functies die:
- een invoer nodig hebben (meestal een getal, datum of categorie) en
een waarde teruggeven (zoals een coördinaat, een kleur, een lengte of een straal)
- Ze worden meestal gebruikt om gegevenswaarden om te zetten (of in kaart te brengen) in visuele variabelen (zoals positie, lengte en kleur).

Zo'n scale kan je zo maken:
```js
let myScale = d3.scaleLinear()
  .domain([0, 10])
  .range([0, 600]);
```
D3 creëert een functie die een invoer tussen 0 en 10 (het domein) accepteert en toewijst aan uitvoer tussen 0 en 600 (het bereik).

Overigens kan je ook een scale creëren die kijkt naar wat is de grootste waarde van de data en neem dan die grootste waarde als laatste punt van de scale. Zoals hieronder te zien in het voorbeeld.
```js
xscale.domain([0, d3.max(filteredData.map(d => +d.listeners))])
```

### Update(), enter() en exit()

De enter() functie moet een element toevoegen aan elk element van de enter selectie.
Dus bijvoorbeeld aan een cirkel.
De update() functie is optioneel en daarmee kan je bestaande elementen bijwerken.
De exit() functie is optioneel en verwerkt HTML en SVG-elementen die moeten worden verwijderd. Hiermee haal je dus elementen weg waar op dat moment geen data voor beschikbaar is.

### Transition

Een transition is een speciaal type selectie waarbij de operators over een bepaalde tijd (bijvoorbeeld 1 seconde) worden toegepast in plaats van onmiddellijk. Een transition kan je bijvoorbeeld op een rectangle of een cirkel zetten.

De tijd dat de transition duurt geef je aan met duration. 
```js
rect.transition().duration(800)
```

Een transition kan ook een delay hebben, hiermee kan je bijvoorbeeld de ene bar na de andere bar pas tevoorschijn laten komen. Dit kan met onderstaande code.
```js
.delay(function(d, i) { return i / n * duration; })
```

### Join

Data join stelt ons in staat om elementen, HTML en SVG elementen, in te voegen, te wijzigen en te verwijderen op basis van de dataset in het bestaande HTML-document. Standaard komt elk item in de dataset overeen met een element in het document. Als de dataset verandert, kan het bijbehorende element ook gemakkelijk worden gemanipuleerd. Data join zorgt voor een nauwe relatie tussen de data en de grafische elementen van het document. Bij join kan je gebruik maken van enter, update en exit.

## Bronnen:
* W3 schools. (z.d.). SVG Tutorial. Geraadpleegd op 8 november 2021, van https://www.w3schools.com/graphics/svg_intro.asp
* D3 in Depth. (2021, 12 mei). Scale functions. Geraadpleegd op 9 november 2021, van https://www.d3indepth.com/scales/
* D3 in Depth. (2021a, mei 12). Enter, exit and update. Geraadpleegd op 9 november 2021, van https://www.d3indepth.com/enterexit/
* D3 wiki. (z.d.). Transitions - D3 wiki. Geraadpleegd op 12 november 2021, van https://d3-wiki.readthedocs.io/zh_CN/master/Transitions/
* tutorialspoint. (z.d.). D3.js - Data Join. Geraadpleegd op 10 november 2021, van https://www.tutorialspoint.com/d3js/d3js_data_join.htm