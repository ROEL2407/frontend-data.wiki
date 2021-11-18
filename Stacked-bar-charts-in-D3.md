Voor het maken van mijn stacked bar chart ben ik gaan zoeken naar meerdere voorbeelden en oplossingen voor problemen. Allereerst ben ik begonnen met het kijken naar het voorbeeld van [www.d3-graph-gallery.com](https://www.d3-graph-gallery.com/graph/barplot_stacked_basicWide.html) waarna ik tegen problemen aanliep die kwamen door mijn data. Hierdoor heb ik de volgende bron geraadpleegd; [bl.ocks.org](http://bl.ocks.org/mstanaland/6100713). Deze data was erg verouderd dus heb ik meerdere functies van d3 zelf op moeten zoeken voor vernieuwende versies ervan. Hierbij kunt u denken aan 
```js
.scale.ordinal()
``` 
naar
```js
.scaleOrdinal()
``` 
of 
```js
.rangeRoundBands([10, width-10], 0.02);
```
naar
```js
    .rangeRound([10, width - 10])
    .padding(0.02);
```

Hierna heb ik meedere functies zoals ``` .stack() ``` of ```.ticks(5)
  .tickSize(-width, 0, 0)
  .tickFormat( function(d) { return d } );
```
op moeten zoeken om te kijken of ik deze nodig had