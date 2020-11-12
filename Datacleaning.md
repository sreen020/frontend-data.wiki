# DATACLEANING

## Survey-Data

Survey-Data
Ik gaan kijken naar de data van vorig blok. Het leek me leuk om te kijken of onze CMD studenten meer katten-mensen zijn of honden-mensen. Deze data was erg “dirty”. In plaats van de dirty data weg te filteren heb ik er voor gekozen om alleen de relevante data mee te nemen. Sommige mensen schrijven met hoofdletters, sommige schreven het ras van hun hond of kat op, sommige noemen het een kat en andere een hond maar de meest verontrustende was toch…. “hont”.

Allereerst heb ik alle values naar kleine letters gezet
```js
chosenData = surveyData.map((answer) => answer[columnName].toLowerCase());
```

In mijn survaydata heb ik (helaas) gewerkt met een hardcoded cleaner. Zo heb ik door de data gekeken welke verschillende values er allemaal waren voor katten en honden en heb ik ze geaccepteerd in de array.

```js
  const conditionOne = ["kat", "katten", "poes"];
  const conditionTwo = ["hond", "teckel", "chihuahua", "Hont"];

  for (key in chosenData) {
    if (conditionOne.some((element) => chosenData[key].includes(element))) {
      catCounter++;
      catArray.push(chosenData[key]);
    } else if (
      conditionTwo.some((element) => chosenData[key].includes(element))
    ) {
      dogCounter++;
      dogArray.push(chosenData[key]);
    }
  }

```
Hier kwamen dus twee arrays uit, 1 voor katten en 1 voor honden. Ik weet dat je niet kunt doen met data van het RDW dus ik moet nog even goed gaan onderzoeken hoe ik dat ga aanpakken. Ik heb hierdoor wel het volle vertrouwen dat dit gaat lukken.


***


## RDW-data
De dataset die ik gekozen hebt, zat redelijk netjes in elkaar. 

***Pluspunten dataset***
- Veel numerieke data 
- Startdatum en einddatum 
- Locatie op een handige manier aangeleverd

***Minpunten dataset***
- Dataset maakt gebruik van “SellingPointId”, dit is een niet uniek getal dat ik nergens voor kan gebruiken.
- Datums worden in YYYYMMDD gegeven
- “SellingPointDesc” geeft niet altijd zelfde informatie
- Lege datum values

Sommige “SellingPointDesc” komen met informatie over hoelang er geparkeerd mag worden of alleen betaald parkeren tussen juni en augustus. Helaas hebben ze dit niet allemaal. De meeste hebben de straatnaam of straatnaam en nummer. Een aantal hebben alleen een nummer… En er zijn er zelfs een paar die alleen “-” hebben. 

```js
{
  areamanagerid: "299"
  location: [
    {
      latitude: "51.930899297"
      longitude: "6.076162452"
    }
  ]
  sellingpointdesc: "Parkeerterrein Haspelstraat"
  sellingpointid: "8704"
  startdatesellingpoint: "20180604"
}
```

***De data opschonen***

Location 
De points op de map worden op de juiste locatie gezet door de location array, hier zit een latitude en een longitude in. Deze heb ik opgeslagen in variabele dmv.

```js

data.forEach(dataRow) {
  const lat = dataRow.location.latitude;
  const long = dataRow.location.longitude;
}

```
Dit geeft me een grote lijst van de locaties van alle objecten. Deze heb ik gebruikt om de “cx” en de “cy” te bepalen.


Datums
Ook heb ik veel gebruik gemaakt van de datums. Deze waardes moesten gesliced worden. Dit heb ik gedaan met onderstaande code.

```js
const years = dataRow.startdatesellingpoint.slice(0, 4)
const months = dataRow.startdatesellingpoint.slice(4, 6)
const days = dataRow.startdatesellingpoint.slice(6, 8)

```
<br>
Voor mijn filter had ik de jaren nodig als buttons. Dit moesten natuurlijk unieke values zijn, je wilt niet 5000 keer 2019 hebben staan. Ook was er een ander probleempje, namelijk de lege datumvalues. Deze lege values moeten ook niet als buttons verschijnen.Dit doe ik in onderstaande code
Er wordt een lege array aangemaakt.
De lege array wordt gevuld met ALLE jaartallen, de lege values worden hier uitgefilterd.

Door het aanroepen van de makeArrUnique functie met als parameter de array gaat hij de unieke values van de array filteren

Uiteindelijk sorteert hij de waardes van klein naar groot om ze te tonen in een logische volgorde.


```js

const arrayWithAllYears = [];

data.forEach(element => {
    arrayWithAllYears.push(element.startdatesellingpoint ? element.startdatesellingpoint.slice(0, 4) : null);
});

const makeArrUnique = (value, index, self) => {
  if (value != null) {
    return self.indexOf(value) === index
  }
}

const filteredUniqueValues = arrayWithAllYears.filter(makeArrUnique)
filteredUniqueValues.sort(d3.ascending)

```

