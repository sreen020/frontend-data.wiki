## Debriefing

Vorige blok hebben we geleerd om data te verwerken en hier een verhaal uit te halen. Dit gaan we nu in praktijk oefenen.

De Volkskrant heeft ons gevraagd om een interessant perspectief uit ruwe data uit te lichten. De data die we krijgen komt van het RDW. Het RDW hebben meer dan duizend datasets, hoe ga je uit al deze data een interessant verhaal creëren? De Volkskrant heeft ons een thema mee gegeven namelijk, “auto’s in de stad”. Dit kan variëren van soort auto’s naar parkeerplaatsen naar navigatieroutes. Kortom, genoeg data waar je iets mee kan doen.


***


## Concept

Na het inspecteren van de RDW datasets kwam ik er één tegen die me erg aansprak, namelijk GEO Verkooppunten (https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEO-VERKOOPPUNT/cgqw-pfbp/data). Deze dataset staat vol met 14.000 objecten van parkeerautomaten in Nederland. De reden dat deze dataset mij zo erg aanspreekt is omdat ze als een van de enige de datums bijhouden. Hier kan je mooie visualisaties en transities mee maken. Ook vind ik het interessant om te werken met betaalautomaten, iedereen maakt er gebruik van maar bijna niemand weet hoeveel er staan en al helemaal niet wanneer deze zijn neergezet.<br>
<br>
Na het kiezen van deze dataset ben ik maar eens goed gaan kijken wat er eigenlijk allemaal in staat en wat ik wil gaan gebruiken. 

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

Ik ben van plan om alle waardes te gebruiken behalve "sellingpointid”. <br>
<br>
Erg leuk hoor al die data maar wat ga ik er nou eigenlijk mee maken? <br>
Uiteindelijk wil ik een kaart van Nederland gaan visualiseren en daar de betaalautomaten op “plotten”. Wanneer je over een van die punten hoverd, krijg je de informatie te zien van dit specifieke datapunt. Uiteindelijk lijkt het mij leuk om te kunnen filteren door alle jaren en zien hoeveel en waar die automaten jaarlijks zijn neergezet.

![](https://github.com/sreen020/frontend-data/blob/main/githubIMG/conceptImg.png)