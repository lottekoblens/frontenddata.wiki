## Week 1

### Dag 1

Vandaag ben ik gaan kijken naar hoe een svg in elkaar zit en wat je hier allemaal mee kan. Ik ben een cirkel gaan maken. Met CSS heb ik vervolgens de kleur van de cirkel verandert met een animatie. 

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

Toen het werkte ben ik de data gaan inladen die ik wilde gebruiken, namelijk de data van Last.fm die ik bij functional programming ook heb gebruikt. Ik ben de juiste properties gaan selecteren en het lukte om de data binnen te halen. Maar de scale was nog niet goed. Zoals te zien op de foto hieronder. De waardes waren groter dan de scale. 

![Screenshot scale wrong](https://github.com/lottekoblens/frontenddata/blob/master/screenshot-scale.png)

De code die ik gebruikte voor de xscale staat hieronder. Hiermee kreeg ik dus een scale die niet groot genoeg was. Hij stopte bij 900.000.
```js
  xscale.domain([0, d3.max(new_data.tracks.track.map(d => d.listeners))]) 
```

Robert heeft toen geholpen om dit goed te krijgen. Dit was de oplossing:
```js
  xscale.domain([0, d3.max(new_data.tracks.track.map(d => +d.listeners))]) 
```

Door de + voor d.listeners te plaatsen, worden de values van listeners gereturnd. Hierdoor kunnen deze values weer in de map worden gebruikt.

Verder heb ik er samen met Sam voor gezorgd dat de data in de visualisatie wordt gesorteerd van meeste listeners naar minste listeners. Dit is gelukt met onderstaande code:

```js
new_data.tracks.track.sort(function (a,b){
    return b.listeners - a.listeners;
  })
```

### Dag 3

Vandaag ben ik de hele dag bezig geweest om mijn filter functie werkend te krijgen. Ik wilde dat de x-as zou veranderen. In plaats van dat het aantal listeners wordt weergeven, wil ik dat er dan de duration van een nummer wordt weergegeven. Ik heb eerst een ander filter gemaakt om te kijken hoe je kan filteren. Dat heb ik met onderstaande code voor elkaar gekregen. Ik heb hierbij gedaan dat wanneer de checkbox gechecked is, dat dan alleen nog het nummer 'Creep' weergegeven moet worden.

```js
d3.select('#filter-us-only').on('change', function() {
  console.log(data)
  // This will be triggered when the user selects or unselects the checkbox
  const checked = d3.select(this).property('checked');
  if (checked === true) {
    const filtered_data = data.filter((d) => d.name === 'Creep');
    update(filtered_data);
  } else {
    update(data);
  }

});
```

### Dag 4

Vandaag kregen we uitleg over transitions en hoe je je visualisatie daar beter mee kan maken.

Daar ben ik mee aan de slag gegaan. Ik wilde dat mijn bars een voor een weergegeven zou worden, dus dat ben ik gaan proberen. Ik kwam erachter dat je dit kon bereiken met een delay. Met onderstaande code is het gelukt.

```js
  rect
    .attr('height', yscale.bandwidth())
    .attr('y', (d) => yscale(d.nameSong))
    // transition for bar chart
    .transition()
    .duration(750)
    // added delay so that every bar comes after the one above
    .delay((d, i) => { return i * 150; })
    .attr('width', (d) => xscale(d.listeners));

  rect.select('title').text((d) => d.nameSong);
}
```

https://observablehq.com/@d3/easing-animations

### Dag 5

Ik ben vandaag bezig geweest met m'n filter verbeteren en dus ook te gaan refactoren. Ik had twee functies die eigenlijk hetzelfde deden, maar alleen voor een andere checkbox een andere property op de x-as liet zien. Dit ben ik gaan aanpassen en ben ik in 1 functie gaan doen.

```js
d3.selectAll('#filter').on('change', function () {
  // This will be triggered when the user selects or unselects the checkbox
  const checked = d3.select(this).property('checked');
  if (checked === true) {
    if(d3.select(this).node().value === 'duration') {
    getDuration(filteredData)
    }
    if (d3.select(this).node().value === 'listeners') {
      update(filteredData)
    }
  } else {
    update(filteredData)
  }
});
```

Verder ben ik me gaan verdiepen in de hover. Dus als je met je muis over een bar heen hovert, dan wil ik dat er bepaalde informatie getoond gaat worden. Dit vond ik best lastig en is me daarom nog niet gelukt.

## Week 2

### Dag 1

Vandaag is het me gelukt om een tooltip te gebruiken zodat de informatie over de bar wordt weergegeven. Ik heb hierbij mijn de functie voor de filter ook aangepast. Ik heb daarbij namelijk gebruik gemaakt van een variabele selection. Deze variabele kon ik dan namelijk gebruiken voor de tooltip. 

```js
const update = filteredData => {
  filteredData.sort(function (a, b) {
    return b.listeners - a.listeners;
  })

  //update the scales
  xscale.domain([0, d3.max(filteredData.map(d => +d.listeners))])
  // with + you return the values of listeners, so it can be used in the map()
  yscale.domain(filteredData.map((d) => d.nameSong));

  //render the axis
  g_xaxis.transition().duration(800).call(xaxis);
  g_yaxis.transition().duration(800).call(yaxis);


  // render the chart with new data
  const rect = g.selectAll('rect').data(filteredData, (d) => d.nameSong).join(
    // entering new elements
    (enter) => {
      const rect_enter = enter.append('rect').attr('x', 0);
      rect_enter.append('title');
      return rect_enter;
    },
    // update
    (update) => update,
    // exit to delete the elements that have no data
    (exit) => exit.remove()
  )
  .on('mouseover', onMouseOver)
  .on('mousemove', onMouseOver)
  .on('mouseout', onMouseOut);

  rect
    .attr('height', yscale.bandwidth())
    .attr('y', (d) => yscale(d.nameSong))
    .transition()
    .duration(800)
    .attr('width', (d) => xscale(d.listeners))

  rect.select('title').text((d) => d.nameSong);

}


// function to show duration of a song on xscale
const getDuration = data => {
  filteredData.sort(function (a, b) {
    return b.duration - a.duration;
  })

  xscale.domain([0, d3.max(data.map(d => +d.duration))])
  yscale.domain(data.map((d) => d.nameSong));

  g_xaxis.transition().duration(800).call(xaxis);
  g_yaxis.transition().duration(800).call(yaxis);

  const rect = g.selectAll('rect').data(data, (d) => d.nameSong).join(
    (enter) => {
      const rect_enter = enter.append('rect').attr('x', 0);
      rect_enter.append('title');
      return rect_enter;
    },
    (update) => update,
    (exit) => exit.remove()
  )  
  .on('mouseover', onMouseOver)
  .on('mousemove', onMouseOver)
  .on('mouseout', onMouseOut);

  rect
    .attr('height', yscale.bandwidth())
    .attr('y', (d) => yscale(d.nameSong))
    .transition()
    .duration(800)
    .attr('width', (d) => xscale(d.duration))

  rect.select('title').text((d) => d.nameSong)
}

function onMouseOver(d, data) {
  // d is the data of the mouse
  const xPosition = d.clientX
  const yPosition = d.clientY

  let toolTipValue
    toolTipValue = data[selection]
  d3.select(this).attr('class', 'highlight')
  d3.select('#tooltip').classed('hidden', false)
  d3.select('#tooltip')
    .style('left', xPosition + 'px')
    .style('top', yPosition + 'px')
  d3.select('#value').text(toolTipValue)
  d3.select('#name').text(data.nameSong)
}

function onMouseOut(d, i) {
  d3.select(this).attr('class', 'bar')
  d3.select('#tooltip').classed('hidden', true)
}

let selection = 'listeners'
d3.selectAll('#filter').on('change', function () {
	const checked = d3.select(this).property('checked')
	if (checked === true) {
		if (d3.select(this).node().value === 'listeners') {
			selection = 'listeners'
      update(filteredData)
		}
		if (d3.select(this).node().value === 'duration') {
			selection = 'duration'
      getDuration(filteredData)
      console.log(filteredData)
		}
	} else {
		update(filteredData)
	}
})

```

Hierna wilde ik mijn code gaan refactoren. Ik wilde de functies update() en getDuration() gaan samenvoegen, omdat ze hetzelfde deden alleen voor andere properties. Hiervoor ben ik voor advies naar Robert gegaan. Hij legde me uit dat ik met een if,else-statements kon gaan werken. Dat ben ik gaan doen. Ik ben toen tot onderstaande code gekomen.

```js
const update = (filteredData, type) => {
  filteredData.sort(function (a, b) {
    if(type === 'listeners'){
    return b.listeners - a.listeners;
    } if (type === 'duration') {
      return b.duration - a.duration;
    }
  })

  //update the scales
  xscale.domain([0, d3.max(filteredData.map(d => {
    if (type === 'listeners') {
      return +d.listeners;
    } else {
      return +d.duration;
    }
  }))])

  // with + you return the values of listeners, so it can be used in the map()
  yscale.domain(filteredData.map((d) => d.nameSong));

  //render the axis
  g_xaxis.transition().duration(800).call(xaxis);
  g_yaxis.transition().duration(800).call(yaxis);


  // render the chart with new data
  const rect = g.selectAll('rect').data(filteredData, (d) => d.nameSong).join(
    // entering new elements
    (enter) => {
      const rect_enter = enter.append('rect').attr('x', 0);
      rect_enter.append('title');
      return rect_enter;
    },
    // update
    (update) => update,
    // exit to delete the elements that have no data
    (exit) => exit.remove()
  )
    .on('mouseover', onMouseOver)
    .on('mousemove', onMouseOver)
    .on('mouseout', onMouseOut);

  if (type === 'listeners') {
    rect
      .attr('height', yscale.bandwidth())
      .transition()
      .duration(800)
      .attr('y', (d) => yscale(d.nameSong))
      .attr('width', (d) => xscale(d.listeners))
  } else {
    rect.attr('height', yscale.bandwidth())
      .transition()
      .duration(800)
      .attr('y', (d) => yscale(d.nameSong))
      .attr('width', (d) => xscale(d.duration))
  }
}
```

Daarna kreeg ik de tip van Jort om met switch statements te gaan werken, in plaats van if,else-statements. Dit ben ik toen gaan proberen.