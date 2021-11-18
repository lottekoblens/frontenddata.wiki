## Week 1

### Dag 1

Vandaag ben ik gaan kijken naar hoe een svg in elkaar zit en wat je hier allemaal mee kan. Hiervoor heb ik een tutorial gebruikt van W3 schools. Ik ben een cirkel gaan maken. Met CSS heb ik vervolgens de kleur van de cirkel verandert met een animatie. 

Bron: W3 schools. (z.d.-b). SVG Tutorial. Geraadpleegd op 9 november 2021, van https://www.w3schools.com/graphics/svg_intro.asp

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

### Dag 2

Vandaag ben ik vooral veel met documentatie bezig geweest en het schrijven van code comments. Ik heb mijn readme geschreven en compleet gemaakt. Daarnaast heb ik nog peer review gedaan. Ik heb gekeken naar de repo van Sam Boot en daar feedback op gegeven.

Verder heb ik alle console.logs verwijdert, omdat deze niet meer nodig waren.

Dit is nu mijn code:

```js
// for this code I used the tutorial of S. Gartzl https://www.sgratzl.com/d3tutorial/
// I changed the code a lot after I followed the tutorial to make it work for my data and change a lot of other stuff
// but I used it as an example 

const margin = { top: 40, bottom: 10, left: 200, right: 20 };
const width = 1100 - margin.left - margin.right;
const height = 600 - margin.top - margin.bottom;

// create sources svg element
const svg = d3.select('body').append('svg')
  .attr('width', width + margin.left + margin.right)
  .attr('height', height + margin.top + margin.bottom);

// group used to enforce margin
const g = svg.append('g')
  .attr('transform', `translate(${margin.left},${margin.top})`);

// scales
const xscale = d3.scaleLinear().range([0, width]);
const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.1);

// axis
const xaxis = d3.axisTop().scale(xscale);
const g_xaxis = g.append('g').attr('class', 'x axis');
const yaxis = d3.axisLeft().scale(yscale);
const g_yaxis = g.append('g').attr('class', 'y axis');

/////////////////////////

d3.json('http://ws.audioscrobbler.com/2.0/?method=geo.gettoptracks&country=netherlands&limit=20&api_key=f2ab12a57fcca396592451123c0c3ba1&format=json')
  .then((json) => {
    data = json.tracks.track;
    deleteUnusedData(data);
    changeKey(data);
    stringToInteger(data);
    sortDuration(data);
    return data
  }).then(cleanedData => {
    filteredData = filterDurationZero(cleanedData);
    update(filteredData);
  }).catch(err => {
    // if something goes wrong, the error is displayed in the console
    console.error(err);
  })

const deleteUnusedData = data => {
  // use forEach to loop over array track. Then I delete the properties that I don't need
  data.forEach(track => {
    delete track.image;
    delete track.mbid;
    delete track.streamable;
  });
}

const changeKey = data => {
  // using a forEach to change the key from 'name' in the array track to 'nameSong'
  data.forEach(track => {
    Object.defineProperty(track, 'nameSong', Object.getOwnPropertyDescriptor(track, 'name'));
    // with the Object.defineProperty() method you can define a 
    // new property on an object or you can change an existing property on an object
    delete track.name;
  })
}

const stringToInteger = data => {
  data.forEach(track => {
    // convert string to Integer for listeners and duration
    track.listeners = parseInt(track.listeners);
    track.duration = parseInt(track.duration);
  })
}

const sortDuration = data => {
  // using sort to display object from highest duration to lowest duration
  data.sort((low, high) => high.duration - low.duration);
}

const filterDurationZero = data => {
  // remove objects whose duration equals to 0
  return data.filter(track => {
    return track.duration > 0;
  })
}

// function to sort the data from high to low
const sortData = (filteredData, type) => {
  filteredData.sort(function (a, b) {
    if (type === 'listeners') {
      return b.listeners - a.listeners
    } else {
      return b.duration - a.duration
    }
  })
}

// function to show amount of listeners on xscale
const update = (filteredData, type) => {
  sortData(filteredData, type);

  //update the scales
  xscale.domain([0, d3.max(filteredData.map(d => {
    // with the if else, the right data will be show on the xscale
    // when type is listeners, the listeners will be show on the xscale
    if (type === 'listeners') {
      return +d.listeners;
    } else {
      return +d.duration;
    }
  }))])

  // with + you return the values of listeners, so it can be used in the map()
  yscale.domain(filteredData.map((d) => d.nameSong));
  // on the yscale the name of the song will be displayed

  // render the axis
  // when the axis are rendered there is a transition that takes 800 milliseconds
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
    // update the data
    (update) => update,
    // exit to delete the elements that have no data
    (exit) => exit.remove()
  )
  // on mouseouver, mousemove, mouseout the function will be called
    .on('mouseover', onMouseOver)
    .on('mousemove', onMouseOver)
    .on('mouseout', onMouseOut);

    // set the height and width of the rectangles and added a transition
  rect
    .attr('height', yscale.bandwidth())
    .transition()
    .duration(800)
    .attr('y', (d) => yscale(d.nameSong))

  // when type is listeners the listeners will be displayed on the xscale
  if (type === 'listeners') {
    rect
      .attr('width', (d) => xscale(d.listeners))
  } 
  // otherwise the duration will be displayed on the xscale
  else {
    rect
      .attr('width', (d) => xscale(d.duration))
  }
}

const onMouseOver = (d, data) => {
  // d is the data of the mouse
  // clientX and clientY are the position of the mouse
  const xPosition = d.clientX
  const yPosition = d.clientY


  let toolTipValue
  // set toolTipValue to the selection
  toolTipValue = data[selection]
  // class is set to highlight
  d3.select(d.target).attr('class', 'highlight')
  // class hidden is set to false, so the class is not used
  d3.select('#tooltip').classed('hidden', false)
  d3.select('#tooltip')
    .style('left', xPosition + 'px')
    .style('top', yPosition + 'px')
  // set text for tooltip 
  d3.select('#name').text('Het nummer ' + data.nameSong)
  if (selection === 'listeners') {
    d3.select('#value').text('heeft ' + toolTipValue + ' luisteraars.')
  } else {
    d3.select('#value').text('duurt: ' + toolTipValue + ' seconden.')
  }
}

function onMouseOut() {
  d3.select(this).attr('class', 'bar')
  d3.select('#tooltip').classed('hidden', true)
}

let selection = 'duration'
// when radiobuttons are being checked this function will execute
d3.selectAll('#filter').on('change', function () {
  const checked = d3.select(this).property('checked')
  if (checked === true) {
    // when the radiobutton of listeners is selected, the update function will be called with a type of listeners
    if (d3.select(this).node().value === 'listeners') {
      selection = 'listeners'
      update(filteredData, 'listeners')
    }
    // when the radiobutton of duration is selected, the update function will be called with a type of duration
    if (d3.select(this).node().value === 'duration') {
      selection = 'duration'
      update(filteredData, 'duration')
    }
  } 
  // when there is no radiobutton being selected, the update function will be called with a type of duration
  else {
    update(filteredData, 'duration')
  }
})
```

### Peer review

Ik heb feedback gekregen op dit project:

- Deel je update functie op. Er staan nu nog meerdere functies in de update functies. Probeer dit in aparte functies te zetten.
- Breid je research uit. Ik heb nog niet alles gedocumenteerd van mijn research, dit moet ik wel doen.

### Dag 3

Ik ben vandaag mijn peer review gaan verwerken. Ik heb mijn research verder uitgebreid en heb mijn update functie opgedeeld. De update functie is opgesplitst in twee functies: updateXscale() en updateRect(). De functie updateXscale() update dus de x-as. Dus hij zet of de data van de duur van een nummer op de x-as of de data van het aantal luisteraars van een nummer. De functie updateRect() geeft de juiste data mee aan bars. En roept ook de onMouseOver en onMouseOut functies aan waardoor de tooltip zichtbaar wordt wanneer de muis over een bar heen hovert.

Verder ben ik nog bezig geweest met de documentatie en het meer compleet maken van mijn wiki.

### Dag 4

Vandaag heb ik de puntjes op de i gezet. Ik heb mijn code helemaal opgeschoond en ik heb mijn code comments compleet gemaakt. Ik heb gecheckt of ik alleen arrow functions gebruikte, dit was nog niet helemaal het geval dus heb ik alle functions die nog geen arrow functions waren, omgezet naar arrow functions. Verder heb ik mijn wiki afgemaakt en mijn readme gecheckt en ook compleet gemaakt.