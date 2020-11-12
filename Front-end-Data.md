# FRONT-END DATA

## Cool functions


***Toon circles op de map***<br>
Met de onderstaande code wordt er voor elk object uit de data een circle gemaakt en dmv longitude en latitude op de juiste plek gezet.
Ook zie je dat er onderaan drie verschillende functies worden aangeroepen aan de hand van een event. Dit zorgt ervoor dat de tooltip zichtbaar wordt met de juiste data

```js

    points.enter()
        .append('circle')
        .attr("r", 3)
        .attr("cx", function(d) { return projection([d.location.longitude, d.location.latitude])[0] })
        .attr("cy", function(d) { return projection([d.location.longitude, d.location.latitude])[1] })
        .on("mouseover", mouseOver)
        .on("mousemove", mouseMove)
        .on("mouseout", mouseOut)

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
