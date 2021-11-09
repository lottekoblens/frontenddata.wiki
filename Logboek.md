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

### Dag 2

Vandaag hebben we uitleg gehad over d3 en zijn we hiermee aan de slag gegaan. Ik heb de [tutorial](https://www.sgratzl.com/d3tutorial/) van Samuel Gratzl bekeken en ben dit in Visual Studio Code gaan zetten. Toen ben ik het daarin werkend proberen te krijgen. 

Toen het werkte ben ik de data gaan inladen die ik wilde gebruiken, namelijk de data van Last.fm die ik bij functional programming ook heb gebruikt. Ik ben de juiste properties gaan selecteren en het lukte om de data binnen te halen. Maar de scale was nog niet goed. Zoals te zien op de foto hieronder. 

![Screenshot scale]('./screenshot-scale.png')