## PROCES
Als ik naar mijn proces kijk van afgelopen weken zie ik veel verandering. Kijk alleen naar de afgelopen 2 weken. Hiervoor wist ik wel van functioneel programmeren was maar snapte eigenlijk niet hoe je dit toe kan passen. Ik vind dit nog steeds lastig alleen het kwartje begint steeds meer te vallen. Zo las ik op internet dat je functional programming niet in 1 keer kunt leren, het is een proces wat tijd kost. Zo ben ik er van overtuigt dat ik het de aankomende 2 weken weer een stuk beter zal toepassen dan nu.

Maar even terug naar het project. Tijdens dit project heb ik meerdere iteraties gedaan. Zo begon in bijvoorbeeld met een:

```js
Data.forEach(row) {
   functie();
   functie();
   functie();
   functie();
}
```

Binnen deze functies werden D3 elementen aangemaakt zoals de circles op de map. Dit werkte goed dus ik liet het staan. Wanneer ik D3 steeds meer begreep merkte ik dat dit alleen maar om D3 heen aan het werken is. Dit kan je veel mooier oplossen met gebruik van:

```js
  function setPoints(data) {
    const points = g.selectAll("circle")
      .data(data)
      points.enter()
    .append("circle")
      .attr("r", 3)
      .attr("cx", function(d) { return projection([d.location.longitude, d.location.latitude])[0] })
      .attr("cy", function(d) { return projection([d.location.longitude, d.location.latitude])[1] })
```

Deze manier van schrijven is niet alleen netter en overzichtelijker maar ook veel handiger om de update en transities te laten werken. Dit soort veranderingen lijken klein maar dit betekende voor mij wel dat ik het echt ging begrijpen.

***

Helaas heb ik mijn oude manier van filteren niet opgeslagen… Ik kan je wel zeggen dat dit een bestand was van +- 60 regels code. Op dit moment gebruikt alleen het updaten in 2 regels code. Dit soort dingen motiveren mij om meer te leren. Eerst snapte ik niet wat er verkeerd aan was want ja, het werkt toch? Maar gelukkig kan ik mijn code steeds beter evalueren en verbeteren. Natuurlijk is er nogsteeds veel te verbeter aan de code in dit project maar het is een goede start. Ik heb ervoor gekozen om met Front-end applications opnieuw te beginnen, nieuwe code, nieuw concept nieuwe manier van werken. Hierdoor kan ik wel kijken naar dingen uit dit project die goed gaan maar ik ga/kan het niet klakkeloos overnemen waardoor ik nu niet de zelfde fouten gan maken als dat ik nu heb gedaan.


***

***.filter***

Ik wilde bepaalde values uit 14.000 objecten halen. Dit had ik in eerste instantie gedaan met een for loop:
```js
Let array = []

for(var = i; i< data.length; I++) {
   if(data[I].year === 2018)
      Array.push(data[i])
}
```

Maar dit kan zoveel beter en mooier, namelijk met een .filter. (meer uitleg over een .filter in: https://github.com/sreen020/frontend-data/wiki/Front-end-Data)

```js

Var array = data.filter(function(dataRow) {
   return dataRow.year === 2018
})

```