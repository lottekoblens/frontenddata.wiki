## Proces

Ik had nog geen ervaring met d3, maar we kregen er uitleg over en een goede tutorial waarmee we aan de slag konden gaan. Namelijk de tutorial van Samual Gratzl. Ik ben de code van de tutorial in Visual Studio Code gaan zetten en het daarin werkend gemaakt. Toen het werkte ben ik de data van mij API gaan inladen. Dit was nog wel even uitzoeken hoe ik dit kon doen, maar uiteindelijk bleek het vrij makkelijk te zijn. 

Ik ben de juiste properties gaan selecteren en het lukte om de data binnen te halen. Maar de scale was nog niet goed. Zoals te zien op de foto hieronder. De waardes waren groter dan de scale.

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
