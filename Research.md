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

## Bronnen:
* W3 schools. (z.d.). SVG Tutorial. Geraadpleegd op 8 november 2021, van https://www.w3schools.com/graphics/svg_intro.asp
* D3 in Depth. (2021, 12 mei). Scale functions. Geraadpleegd op 9 november 2021, van https://www.d3indepth.com/scales/