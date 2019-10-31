# SPARQL introductie

Op de tweede dag van de tech-track hebben we een introductie gekregen van [SPARQL](https://nl.wikipedia.org/wiki/SPARQL). SPARQL is een query language die wij de komende weken gaan gebruiken om data op te halen uit de database van de musea. Deze introductie bestond uit een uitgebreid college over de taal. Tijdens het college werd live voorbeelden gegeven van de verschillende opties. Naast het college hebben we ook een link gekregen naar een site waar voorbeelden staan.

Ik ben na het college met de voorbeelden aan de slag gegaan om te kijken of ik mijn data kon ophalen. Ik heb gekeken naar de verschillende manieren om data op te halen maar de meest voor de hand liggende manier was geen optie. Ik wil namelijk mijn data ophalen door middel van een zoekterm. En wil dan in ieder data object controleren of dit woord voorkomt in het object. 

Ik heb online gezocht naar een methode om dit te doen. Maar de voorbeelden die ik vond leken niet te werken in mijn query. Ik heb daarom geprobeerd om op een andere manier mijn data te verzamelen. Ik heb veel verschillende variabelen gepakt om een zo specifiek mogelijk zoekresultaat te kijken. Ik heb locatie, tijdsperiode, type van product, en onderwerp meegenomen in mijn query (zie onderstaande code)

`SELECT ?cho ?title ?desc ?yearSpan ?placeName ?type ?imageLink WHERE {`
    
   	<https://hdl.handle.net/20.500.11840/termmaster6917> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .

   	?cho dct:spatial ?place ;
        dc:type ?type ;
        dct:created ?yearSpan ;
        edm:isShownBy ?imageLink ;
        dc:description ?desc ;
        dc:title ?title .
   	FILTER langMatches(lang(?title), "ned")
`}`

Door deze query krijg in een hoop data die ik wilde hebben. Maar ik krijg helaas ook een hoop data dat ik niet nodig heb. Ik heb besloten om het voor deze eerste week even met rust te laten en er begin volgende week mee verder te gaan.
