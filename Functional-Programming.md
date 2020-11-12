## FRONT-END Functional programming

***Waarom is functional programming handig?***<br>
Met gebruik van functional programming zorg je ervoor dat het duidelijk is wat er gebeurt en wat er aangeroepen wordt. Dit betekend vooral dat je minder bugs krijgt en vooral sneller bugs kan fixen. Omdat je functies meerdere keren gebruikt hoef je ook minder code te schrijven. Hierdoor wordt je code leesbaarder en overzichtelijker (niet iedereen is het hier mee eens).

***Wat is functional programming?***<br>
Het doel van functional programming is dat je jouw code zo schrijft dat de functies meerdere keren gebruikt kunnen worden. 

```js
Let amount = 10;

function addAmount() {
   amount = amount + 2;
   return amount;  
}
// result == 12
```

Het voorbeeld hierboven werkt, alleen we maken hier geen gebruik van functioneel programmeren… Deze functie werkt alleen voor de variable “amount”, stel dat er straks een nieuwe variable bijkomt waar ook 2 aan toegevoegd moet worden… dan zouden we deze functie 2 keer moeten schrijven? Of toch niet? <br>
In dit voorbeeld wordt er gebruik gemaakt van een parameter. Dit zorgt ervoor dat de dezelfde functie meerdere keren kan aanroepen met verschillende values. 

```js

function addAmount(amount) {
  return amount +  2;
}

addAmount(10);
addAmount(50);
// result == 12
// result == 52

```

Je hebt meerdere manieren om door een dataset/array heen te loopen. Zo kan je gebruik maken van een for loop of je maakt gebruik van een .map of een .foreach:

Hier map (loop) ik door de survayData heen en kijk zet ik de values van die specifieke columnName naar kleine letters. Deze functie heb ik zo geschreven omdat ik het zo makkelijk kan ombouwen, bijvoorbeeld voor een update. Ik hoef dan alleen maar de columnName aan te passen en andere data wordt gegenereerd. 

```js 
let columnName = "huisDieren";
chosenData = surveyData.map((answer) => answer[columnName].toLowerCase());
```

In het voorbeeld hieronder gebruik ik een foreach om door de data heen te loopen. 
```js
let arrayWithAllYears = [];

data.forEach(element => {
  arrayWithAllYears.push(element.startdatesellingpoint);
});
```


Wat je ook veel gebruikt met functional programming is het voorbeeld hieronder: Deze functie wordt aangemaakt als een anonieme functie en wordt geassigned aan de variable “addAmount”, 

```js

var addAmount = function() {…}

```


***


***High-order functions***<br>
Hierboven zien we dat je een functie kan meegeven aan een variable, je kan hierdoor ook een functie meegeven aan een andere functie. Dit is een high-order function.
Een voorbeeld van een high-order function is een .filter. Hieronder zie je een voorbeeld hoe ik filter heb gebruikt in mijn project.

In de parameter van een .filter kan een andere functie als callback meegegeven worden. Hij verwacht een true of een false terug te krijgen. Aan de hand van deze true of false zet hij de value/object in de array.

```js

    const makeArrUnique = (value, index, self) => {
      if (value != null) {
        return self.indexOf(value) === index
      }
    }

    const filteredUniqueValues = arrayWithAllYears.filter(makeArrUnique)

```


***

***Async Await***<br>
Hier haal ik de data op met gebruik van een async functie. Hierdoor haalt hij eerst de data binnen en daarna zet hij deze data om naar Json en pas daarna wordt de data mee gestuurd met een functie.

```js
async function getData(url) {
  const res = await fetch(url);
  const data = await res.json();
  
  showSellingpoint(data);
}
```

***Promises***<br>
je kan de data ook fetchen dmv een promise. Hier gebeurt precies hetzelfde alleen in plaats van wachten op de op de await, belooft (promise) hij dat er na de response iets anders gebeurt (.then). 

```js
export default function () {
  return fetch("https://cartomap.github.io/nl/wgs84/gemeente_2020.topojson")
    .then((res) => res.json())
    .then((data) => {
      return data;
    });
}
```

Ook dit kan je in een variable meegeven:
Deze functie wordt pas uitgevoerd als de data binnengehaald is.
```js
export const zoomFunction = nlData().then((data) => {
```

***

In deze functie map ik door de huisDieren array van de data en kijk ik wanneer en hoevaak het woord kat of hond in de dataset staan. Sommige mensen hebben hond bijvoorbeeld chihuahua, teckel en zelfs hont genoemd. Deze waardes moeten ook meegenomen worden als hond. Als je kijkt naar het eerste code voorbeeld zie je dat ik een nieuwe value toevoeg dmv: dataset[key].includes("nieuweValue"). Stel je voor ik heb straks 30 manieren voor het opschrijven van hond dan gaat dit een hele lange statement worden.

```js
if (chosenData[key].includes("kat") || chosenData[key].includes("geen")) {
   catCounter++;
   catArray.push(chosenData[key]);
}
```

Ik ben verder gaan zoeken naar een betere manier om dit te voorkomen. Ik heb een lege array gedefineerd die conditions heet, hier zet ik de value's zoals "hont" in en door de code hieronder zoekt hij door de dataset naar deze value's en push hij ze in een lege array.

```js
if (conditions.some((element) => chosenData[key].includes(element))) {
   catCounter++;
   catArray.push(chosenData[key]);
}
```