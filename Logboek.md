## Week 1

### Dag 1

Vandaag ben ik gaan kijken naar hoe een svg in elkaar zit en wat je hier allemaal mee kan. Ik ben een cirkel gaan maken. Met CSS heb ik vervolgens de kleur van de cirkel verandert in een animatie. 

Bron: https://www.w3schools.com/graphics/svg_intro.asp

``` html
<svg width="100" height="100">
   <circle cx="50" cy="50" r="40"/>
</svg>
```
```css
circle {
    stroke: black;
    stroke-width: 4;
    fill: red;
    animation-name: animation;
    animation-duration: 3s;
}

@keyframes animation {
    from {fill: red;}
    to {fill: white;}
}
```