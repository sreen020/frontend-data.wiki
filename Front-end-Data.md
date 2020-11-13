# FRONT-END DATA

## Cool functions

***Update circles op de map***

In mijn project worden standaard alle circles getoond. Wanneer je op een filter button klikt zullen deze punten updaten. Dit gebeurt door de meegekregen data te updaten. In het stuk code hieronder zie je hoe dit gaat. Allereerst gaat D3 de points/circles selecteren (deze zijn er nog niet). Daarna maakt hij voor elk object uit de database een <circle> element aan. Deze circles worden door de cx en cy attributen op de juiste plek neergezet. Wanneer er meer circles op de map zijn dan objecten in de data zal hij de overige/onnodige elementen verwijderen door de .exit en .remove functies. Uiteindelijk roep ik deze functie aan met de geüpdate data. Er zullen nu punten bijkomen of weggehaald worden aan de hand van de nieuwe data en deze worden in de circles gezet op de juiste plek.

```js
 function setPoints(data) {
    const points = g.selectAll("circle").data(data)

    // CREATE
    points.enter()
        .append("circle")
        .attr("r", 3)
        .attr("cx", function(d) { return projection([d.location.longitude, d.location.latitude])[0] })
        .attr("cy", function(d) { return projection([d.location.longitude, d.location.latitude])[1] })
        .on("mouseover", mouseOver)
        .on("mousemove", mouseMove)
        .on("mouseout", mouseOut)

    // REMOVE
    points.exit()
          .remove()


    //UPDATE
    function changeYear(i) {
      const filteredYear = data.filter(row => row.startdatesellingpoint ? row.startdatesellingpoint.slice(0, 4) == i : null)
      setPoints(filteredYear);
    }
```

***

***Ophalen van de data***<br>
Hier haal ik de data op met gebruik van een async functie. Hierdoor haalt hij eerst de data binnen en daarna zet hij deze data om naar Json en pas daarna wordt de data mee gestuurd met een functie.

```js
async function getData(url) {
  const res = await fetch(url);
  const data = await res.json();

  showSellingpoint(data);
}

```

***

***Toon circles op de map***<br>
Met de onderstaande code wordt er voor elk object uit de data een circle gemaakt en dmv longitude en latitude op de juiste plek gezet. <br>
Ook zie je dat er onderaan drie verschillende functies worden aangeroepen aan de hand van een event. Dit zorgt ervoor dat de tooltip zichtbaar wordt met de juiste data

```js

      const points = g.selectAll('circle')
        .data(data)
        .enter()
        .append('circle')
        .attr("r", 3)
        .attr("cx", function(d) { return projection([d.location.longitude, d.location.latitude])[0] })
        .attr("cy", function(d) { return projection([d.location.longitude, d.location.latitude])[1] })
        .on("mouseover", mouseOver)
        .on("mousemove", mouseMove)
        .on("mouseout", mouseOut)

```

D3 werkt op een aparte manier, je moet namelijk een DOM element selecteren dat nog niet bestaat, in dit geval circle. Door het gebruik van **.enter** identificeert hij zich als het DOM element die toegevoegd moet worden als de array langer is dan het aantal elementen dat er staan. Als er nog geen van deze elementen staan voegt hij er evenveel toe als het aantal objecten in .data. Door hierna .append('circle') te doen weet hij welk element hij moet toevoegen en hier kan je dmv .attr ook attributen aan meegeven.<br>
Dit zelfde kan je doen met **.exit()** en **.remove**. Wanneer het aantal values uit jouw array minder is dan het aantal DOM elementen kan je die weghalen door het volgende te doen:

Stel je voor dat in deze div 10 P elementen staan. Je past de data aan waardoor je nog maar 3 objecten in de .data hebt staan. Door de onderstaande code haalt hij de overige/onnodige elementen weg.

```js
d3.select("div")
  .selectAll("p")
  .data(data)
  .exit()
  .remove();
```

***

***Positionering van de tooltip***<br>
Eén van de bovenstaande functies is de “mouseMove”. Deze functie zorgt ervoor dat de tooltip op de juiste plek in je scherm verschijnt. Dit heb ik gedaan door naar het mouse event te kijken, in dit event staan X en Y waardes van de scherm. 
```js

  function mouseMove(event) {
    tooltip
      .style('top', (event.pageY-10)+'px')
      .style('left',(event.pageX+10)+'px')
      .style("opacity", 1.0)
  }

```

***

***Filter op jaren***<br>
Mijn dataset bevat veel verschillende jaren. Deze dataset kan geüpdatet worden in 2021, het zou niet zo moeten zijn dat je met de hand 2021 bij de filter opties moet zetten toch? In het kopje <a href=“https://github.com/sreen020/frontend-data/wiki/Datacleaning”>Cleaning Data</a> is te zien hoe ik ervoor zorg dat ik de unieke jaren in een array krijg. Voor elk jaar wil ik een (radio) button hebben die de getoonde data kan filteren zonder page-reload. 

Met de code hieronder filter ik door alle objecten en selecteer ik alleen de objecten waarvan het jaar gelijk is aan het (door de gebruiker) geselecteerde jaar. Omdat er een paar lege datum values in de dataset staan filter ik deze eruit dmv null assignen.  

```js

    function changeYear(i) {
      const filteredYear = data.filter(row => row.startdatesellingpoint ? row.startdatesellingpoint.slice(0, 4) == i : null)
      setPoints(filteredYear);
    }

```
Dit is het resultaat:
![](https://github.com/sreen020/frontend-data/blob/main/githubIMG/filter.png)


***

***Trigger de zoom functie***<br>
Deze functie wordt getriggert wanneer je op een gemeente klikt. De code hieronder zorgt ervoor dat je automagisch inzoomt op die specifieke gemeente. 

Wat gebeurt hier?<br>
- Allereerst maak je een variable aan met de path coordinaten van de geklikte gemeente
- Event.stopPropagation zorgt ervoor dat alleen dit element wordt aangeklikt, dit klinkt standaard maar normaal wordt alle parent elementen ook automatisch aangeklikt.
- Dmv d3.zoom past hij de scale van de zoom aan dmv een ingewikkelde formule die ik van een <a href=“https://observablehq.com/@d3/zoom-to-bounding-box”>website</a> heb.

```js

  function clicked(event, d) {
    const [[x0, y0], [x1, y1]] = path.bounds(d);
    event.stopPropagation();
    area.transition().style("fill", null);
    d3.select(this).transition().style("fill", "#2e5f74");
    svg
      .transition()
      .duration(750)
      .call(
        zoom.transform,
        d3.zoomIdentity
          .translate(width / 2, height / 2)
          .scale(
            Math.min(8, 0.9 / Math.max((x1 - x0) / width, (y1 - y0) / height))
          )
          .translate(-(x0 + x1) / 2, -(y0 + y1) / 2),
        d3.pointer(event, svg.node())
      );
  }

```