In de eerste week heb ik een poging gedaan om mijn data op te halen maar liep tegen het probleem aan dat ik niet door de data kon zoeken met een bepaalde zoekterm. Meer informatie over vorige week [hier](https://github.com/MarcKunst/frontend-applications/wiki/SPARQL-introductie).

Ik ben deze week verder gegaan met het verbeteren van mijn query. In de loop van de afgelopen tijd is er door de docent een voorbeeld toegevoegd dat door de volledige tekst zoekt naar een specifiek woord en alle objecten terug geeft waar dat woord in voor komt. Ik heb dit voorbeeld gepakt en heb het op mijn eigen zoekterm toegepast. Daarnaast ben ik gerichter gaan zoeken op de types van de objecten die ik terug krijg. Ik wil namelijk alleen maar wapens en uitrusting terug krijgen en geen schilderijen of portretten. De query ziet er nu als volgt uit.

### Query voor het ophalen van objecten met het woord "samoerai"er in:

`SELECT (SAMPLE(?cho) AS ?choSample) ?title ?desc ?type ?imageLink ?yearSpan WHERE {`
  
  `VALUES ?type { "schouderstuk ; onderdeel van wapenrusting" "armstuk ; onderdeel van wapenrusting" "helm met nekstuk ; onderdeel van wapenrusting" "beenstuk ; onderdeel van wapenrusting" "zwaardstootplaat (tsuba)" "schoen ; onderdeel van wapenrusting" "zaag ; noko" "borstpantser (onderdeel) ; onderdeel van wapenrusting"}`
  
  `?cho (dc:title | dc:description) ?fulltext ;`
  
  `dc:type ?type ;`
  `dct:created ?yearSpan ;`
  `edm:isShownBy ?imageLink ;`
  `dc:description ?desc ;`
  `dc:title ?title .`
  `FILTER (REGEX (?fulltext, "samoerai"))`
  `FILTER langMatches(lang(?title), "ned")`
`}`

Ik krijg met deze query heel gericht de data binnen die ik nodig heb voor mijn app. Maar ben nog niet klaar met het SPARQL. Ik moet naast deze data ook een aparte query ophalen die voor mij een lijst genereert met de meest relevante items. Deze query gebruik ook om de verschillende attributen lijst te genereren. Ik heb hier de volgende query voor geschreven.

### Query voor het genereren van mij attributen lijst

`SELECT ?type (COUNT(?type) AS ?Amount)  WHERE {`
    
   	`<https://hdl.handle.net/20.500.11840/termmaster6917> skos:narrower* ?place .`
   	`?place skos:prefLabel ?placeName .`

   	`?cho dct:spatial ?place ;`
        `dc:type ?type ;`
        `dct:created ?yearSpan ;`
        `edm:isShownBy ?imageLink ;`
        `dc:description ?desc ;`
        `dc:title ?title .`
   	`FILTER langMatches(lang(?title), "ned")`
  	`FILTER (REGEX (?desc, "samoerai"))`

`}`
`ORDER BY DESC(?Amount)`

met de `FILTER (REGEX (?desc, "samoerai"))` zoek ik ook in deze query naar objecten waar "samoerai" in de beschrijving staat. 

Met deze 2 queries heb ik alle data die ik nodig heb om mijn app werkend te krijgen met echte data die ik ophaal uit de database.