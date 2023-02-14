# Visitekaartje
## Opdracht
Met behulp van de database die te bereiken is via de API op whois.fdnd.nl, heb mijn visitekaartje (re)designed.

***

## Analyse
Tijdens het analyseren ben ik eerst begonnen met nodejs te installeren, daarna heb mijn visitekaartje van sprint 1 gepakt en geplakt in mijn nieuwe geforkte leertaak. Dit was allemaal beschreven in de leertaak. <br>
Hierna heb mijn data aangevuld op **whoisfdnd** wat ik later ga gebruiken in mijn visitekaartje. 

<img width="285" alt="image" src="https://user-images.githubusercontent.com/112857932/218571081-13a4cc28-9d0b-447b-81ab-4fb0241ca877.png">

***

## Ontwerpen
Ik heb mijn eerst visitekaartje uit sprint 1 gebruikt, ik heb wat kleine dingetjes aangepast zoals margin gebruikt inplaats van "br", background/ color veranderd. 

### Oude Versie:
<img width="640" alt="image" src="https://user-images.githubusercontent.com/112857932/218596785-e1968238-2c34-4906-a386-0b7011834ffa.png">


### Huidige Versie:
<img width="640" alt="image" src="https://user-images.githubusercontent.com/112857932/218597020-607635a8-bbe9-41fe-836c-beedeaa3cb0c.png">

***

## Bouwen
Ik heb mijn data die ik eerder had ingevuld uit de API gehaald, mijn **name/ avatar/ bio**. Zie hieronder: <br>

```js

const url = 'https://whois.fdnd.nl/api/v1/member/badr-amara'  
const data = await fetch(url).then((response) => response.json())

```

```node

<div id="card">
  // avatar 'logo' uit de Api halen
  <img src= "<%= member.avatar %>" alt="avatar van <%= member.name %>" />
  <div class="text">
  // mijn naam en bio uit de Api halen
  <h2> <%= member.name %> </h2> 
  <p> <%= member.bio.html %> </p>
  </div>

```

***

## Integreren

Mijn Visitekaartje is gepubliceerd via cyclic: https://good-jade-perch-gown.cyclic.app/

## Testen

Met **npm start** heb ik op de live-server gekeken en door mijn klasgenoten & Koop getest, ik heb wat feedback gekregen, nu ben er mee bezig om all die issue te verwerken.
