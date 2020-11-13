## 21-10-2020
**Wat heb ik gedaan vandaag?**<br>
Ik heb vandaag freecodecamp cursus afgerond en heb een beginnetje gemaakt met de dataset. Ik wil goed leren filteren  dus ik heb besloten om te kijken naar huisdieren.

**Wat ga ik nog doen?**<br>
Ik ga hier morgen hard aan werken en zorgen dat ik zo snel mogelijk een goed beeld krijg van hoe ik ervoor sta en waar ik uiteindelijk naar toe wil.

**Waar loop ik tegenaan?**<br>
Op dit moment nog niet echt maar ik verwacht dat dat morgen wel zal gebeuren.


***


## 22-10-2020
**Wat heb ik vandaag gedaan?**<br>
Vandaag heb ik het idee dat ik in mij hoofd had om te maken al ver geschopt. In eerste instantie had ik geen idee hoe ik dit zou gaan doen maar na 2 keer vastlopen ben ik nu al een heel eind. Ik merk ook erg aan mijzelf dat ik het steeds leuker begin te vinden en in plaats van 4 uur stipt klaar zijn ben ik vandaag al tot 18:20 bezig (voor mij betekend dit redelijk wat :)). 

**Wat ga ik morgen doen?** <br>
Morgen ga ik dit concept afronden en kijken naar de dataset voor volgende week. Hopelijk heb ik morgen ook een goed idee over welke richting ik op wil gaan met de data. Ook ga ik mijn wiki en readme inrichten en zover mogelijk invullen voor het gesprek.

**Waar loop ik tegenaan?**<br>
Op dit moment loop ik nergens meer tegenaan, eerder vandaag wel. Victor heeft mij hier mee geholpen. Ergens vandaag had ik ook +- een half uur waar ik niks van bergreep omdat mijn queryselector of getElementById niet werkte. Ik heb hier veel te lang naar gekeken en gescholden. Uiteindelijk kwam ik er achter dat ik de javascript bovenaan de html linkte…

***

## 26-10-2020
Vandaag heb ik mijn concept helemaal rond. Ik heb het nog niet op papier staan maar ik ben gedreven en gemotiveerd om dit concept om te zetten naar een interactieve visualisatie.<br>
<br>
Ik wilde al graag iets doen met mijn eigen stad, Amsterdam. Amsterdam wilt eigenlijk helemaal geen auto’s meer in de stad hebben, natuurlijk is dit niet te doen maar ze proberen wel steeds meer om de auto’s buiten de stad te houden. Hier zijn ze al jaren mee bezig. Ik heb gezocht in de RDW dataset naar parkeergarages maar toen kwam ik tot de conclusie dat deze juist ondergronds komen om de auto’s uit het zicht te houden. Eigenlijk moet ik gaan kijken naar de auto’s die op straat geparkeerd zijn, maar hoe… 

Uiteindelijk vond ik een dataset met verkooppunten, in eerste instantie wist ik niet zo goed wat ik hierbij moest denken maar dit was precies wat ik zocht. Verkooppunten staat voor parkeerautomaten op straat. Aan de hand van deze data kan ik dus bekijken of er ieder jaar steeds meer of minder parkeerautomaten worden geplaatst. 

**Uiteindelijke hoofdvraag**<br>
Amsterdam wilt steeds minder auto's in de stad hebben, heeft dit invloed op de aantal parkeerautomaten die er worden neergezet en weggehaald?

Hierna heb ik een begin gemaakt aan het opschonen van de data, meer hierover in het logbook van morgen.


***

## 27-10-2020
**Data van location**
Gisteren heb ik een mooi concept voor mijzelf gevormd. Vandaag ga ik kijken welke data ik nog meer nodig heb. 

Namelijk: locatie, de datum waarop een parkeer automaat is geplaatst en de datum waarop een parkeer automaat is weggehaald.

Dit heb ik vandaag proberen binnen te halen naar een goed en leesbaar formaat. Op dit moment weet ik nog niet hoe ik het uiteindelijk wil hebben dus ik ga het allemaal heel generiek opzetten.

**Datum**
De datums heb ik gescheiden in 3 variable namelijk DD, MM en YYYY. Zo kan ik dit straks in elk format neerzetten als ik met D3 ga werken.

**Locatie**
De locatie wordt in een object gezet met twee waardes, latitude en longitude. Net als met de datums zet ik ze in 2 aparte variable omdat ik nog geen onderzoek heb gedaan naar de manier hoe D3 ze wilt hebben.

Code is te zien op:
https://github.com/sreen020/functional-programming/wiki/Functional-Programming


***

## 28-10-2020
Vandaag hebben we een livecoding college gehad dat ging over modules. Dit college vond ik niet heel erg duidelijk dus ben ik zelf meer onderzoek gaan doen naar modules op internet. Ik heb hier veel verschillende manieren van in en exporteren gevonden. Ik ben nu opzoek naar de handigste. Ook heb k vandaag veel aan mijn readme gewerkt en de gekregen feedback ook gelijk verwerkt. Ik ga morgen vragen aan robert, Danny of Laurens om nog even persoonlijke feedback te krijgen op mijn readme. En dan wordt het voorbereiden op vrijdag.


***

## 29-10-2020
Morgen is er een eerste beoordeling op mijn repo. Vandaag heb ik hier veel tijd in gestoken. Ik heb aan Danny, Chelsea, Gijs en Victor gevraagd of zij mijn repo even wilde bekijken. Hier heb ik goeie feedback op gekregen. Ik kwam ook tot de conclusie dat ik mijn survey-data en mijn rdw-data in dezelfde repo moest hebben. Dit zorgde voor enige conflicten waar zelfs Gijs zelf even geen raad mee wist, uiteindelijk kwam hij met een andere methode die gelukkig wel werkte. 

Ook heb ik vandaag Victor z’n repo bekeken maar ik mocht alleen naar zijn codes kijken omdat hij de rest later vandaag of morgen nog wilt perfectioneren. 

Ik heb veel positieve berichten gekregen over mijn repo, vooral over de onderzoeksvraag. Morgen ga ik aan de slag met D3, hier kijk ik eigenlijk de hele week al naar uit!

Feedback hier terug te lezen:
https://github.com/sreen020/functional-programming/issues


***


## 2-11-2020

Hi guys, Curre… Sjoerd here,
Hier is de dag dan, de dag dat ik met D3 aan de slag ben gegaan. Allereerst heb ik de tutorials van Curren gekeken waarin hij uitlegt over VizHub en D3. Hierna ben ik maar begonnen met de eerste opdracht, namelijk een smiley maken in D3. Het is misschien een “simpele” begin opdracht maar ik heb heel veel geleerd van dit. Ik heb meerdere mensen horen zeggen dat ze deze zogenaamde onzin opdracht over willen slaan maar ik adviseer iedereen om deze 45 minuten course te kijken!

Na het maken van deze fantastische smiley ben ik begonnen aan het echte werk. Uiteindelijk wil ik een kaart gaan maken dus heb ik de Curren course gedaan: “Let's make a map with D3.js!” Dit ging verbazingwekkend goed. Ik snapte het en kreeg al snel het idee dat ik dit goed zou kunnen implementeren in mijn eigen project. 

D3 leek opeens niet meer zo eng.

Smiley: https://vizhub.com/sreen020/2d48446d79d540a2a999965c3947655f
World map: https://vizhub.com/sreen020/24378349a4fa4fbdbeaf9ba60e7ac3b6


***


## 3-11-2020

Gisteren heeft mij erg geholpen met mijn symposter syndrome. Ik had (eigenlijk voor het eerst dit blok) het idee dat alles helemaal goed ging komen. Met deze instelling ben ik vandaag opgestaan. Na het maken van een wereldkaart ben ik benieuwd geworden hoe dit zit met mijn uiteindelijke doel, de kaart van Nederland.

Ik ben verder gaan werken in vizhub en ben verder gaan bouwen op de wereldkaart van gister. Allereerst liep ik tegen iets aan, de data. Ik kon wel de optrek en de provincies van Nederland vinden maar de steden of gemeentes niet. Uiteindelijk kwam ik op een website die je data geeft van alle gemeentes in heel Nederland. 

Na een paar tegenslagen kwam er uiteindelijk een mooie kaart van Nederland uit die gesplitst is in gemeentes. Dit geeft me een goed gevoel! Danny stuurde mij een link om te scalen naar de bounding box van je SVG. Hier heb ik het laatste uur naar gekeken maar moet ik nog aan beginnen.


***


## 4-11-2020
Vandaag heb ik niet al te veel kunnen werken aan mijn code, we hadden vandaag veel college’s en meetings. Wel heb ik een beginnetje gemaakt aan de bounding scale functie.


***


## 5-11-2020
De bounding scale functie is lastiger dan gedacht. Ik krijg veel errors waar weinig over te vinden is op google. Ook liep ik in het begin tegen errors aan die uit de D3 bestanden kwamen. Al snel kwam ik er achter dat het dan alsnog aan mijn eigen bestanden lag. 

Aan het eind van de dag heb ik het nog steeds niet voor elkaar om in te zoomen. Wel ben ik een stuk verder gekomen. 


***


## 6-11-2020
Vandaag heb ik veel lopen schelden tegen mijn laptop… Alles ging mis en ik heb eigenlijk de hele dag besteed aan errors. Helaas moet ik de dag nu afsluiten met een nog steeds niet werkende zoom functie. Ik heb er over nagedacht om dit te skippen en pas op het eind te implementeren maar dat ga ik toch maar niet doen. Ik heb Gijs een bericht gestuurd en hij gaat Maandag even met me kijken waar de errors vandaan komen.


***


## 9-11-2020
Gijs to the rescue!<br>
Rowin (zelfde probleem), Gijs en ik hebben bijna 2 uur met elkaar in een call gezeten om de problemen op te lossen. Uiteindelijk zijn we er uitgekomen. Ik ben erg blij dat het opgelost is maar teleurgesteld in de oorzaak van het probleem. Na heel veel verschillende dingen proberen zijn we maar gaan kijken naar de versies van D3 en de andere packages en ja hoor. De topojson package was een andere update dat de D3 zelf… met een simpele link was het allemaal opgelost. Na al het “kloten” op het probleem te vinden moest de code nog wel een beetje herschreven worden maar dit was zo gedaan.


TopoJson: https://cartomap.github.io/nl/
https://vizhub.com/sreen020/f29bf760c4ef40efaa0343794f63e1d0

***


## 10-11-2020
Vandaag gaan we werken aan de update functie. Ik wil uiteindelijk op een jaar kunnen klikken en alleen de punten op de map zien die uit dat jaar komen. Hoe ga ik dit doen?

Ik heb een lijstje voor mijzelf gemaakt met dingen die ik nodig heb:

- De (unieke) jaren uit de data halen, dit worden knoppen om te filteren
- Automatisch een array maken met de objecten uit het geselecteerde jaar
- Van deze array de juiste informatie klaarzetten voor de update functies
- De punten weghalen met een exit en remove en de nieuwe punten neerzetten op de juiste locaties
- Ook wil ik het aantal punten zien dat er op dat moment op de kaart staan.

Wanneer ik dit voor mijzelf zo opschrijf werkt dit een stuk handiger en overzichtelijker. In mijn wiki staat elke stap beschreven met een stuk code erbij. 


***


## 11-11-2020

Vandaag is het schoonmaakdag. Alle functionaliteiten die ik op dit moment kan realiseren zitten in mijn project. Nog niet alles is even netjes geschreven. Vandaag ga ik hier aan werken.

Zo had ik bijvoorbeeld een foreach om de functie heen die de circles met D3 aanmaakt… Door dit te doen werk je om D3 heen. Ik heb dit nu aangepast door de onderstaande code te gebruiken. Hierdoor loopt hij met D3 door de objecten uit de .data en genereert hij een <circle> elementen voor elk object.

```js
  function setPoints(data) {
    const points = g.selectAll("circle")
      .data(data)
      .enter()
    .append("circle")
       .attr("r", 3)
       .attr("cx", function(d) { return projection([d.location.longitude, d.location.latitude])[0] })
       .attr("cy", function(d) { return projection([d.location.longitude, d.location.latitude])[1] })

```

Ik heb vandaag ook gelet op code conventions. Zo heb ik bijvoorbeeld consistentie gebracht in het aantal quotes, ik heb nu overal dubbelquotes. Normaal gebruik ik plugins als: “Prittier” en “ES Lint” maar deze werken niet goed samen met D3. Dus ik heb extra goed moeten letten op de indentation (aantal spaties pet tab) om mijn code overzichtelijk te houden. Een andere convention waar ik op heb gelet ik de benaming van mijn variabele en functies. Dit moeten duidelijke namen zijn waarmee iemand anders zo mee door kan werken.

Ook heb de sommige functies verplaatst waardoor het leesbaarder is van boven naar beneden. ***COMMENTS*** Voor vandaag had ik bij veel stukken code ook comments staan maar andere delen helemaal niet… Ik moet dit mijzelf aanleren om standaard en altijd duidelijke comments te schrijven. Dit heb ik nu ook gedaan.

***

## 12-11-2020
Vandaag heb ik mijn code live gezet op GitHub pages. De rest van de dag heb ik gewerkt aan mijn wiki.

***Link wiki: https://github.com/sreen020/frontend-data/wiki***<br>
***Live link: https://sreen020.github.io/frontend-data/***
