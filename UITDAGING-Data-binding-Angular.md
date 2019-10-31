### Het probleem

terwijl ik met mijn app bezig was ben ik tegen een probleem aangelopen waar ik veel moeite mee heb gehad. Het probleem is was al volgt: Ik heb een lijst met verschillende attributen die horen bij de uitrusting van de samoerai. (zie afbeelding hieronder)

![Schermafbeelding 2019-10-31 om 22 35 03](https://user-images.githubusercontent.com/45428822/67987873-cb3d5400-fc2e-11e9-8d3d-12d7d52af2ee.png)

Deze lijst haal ik op met en aparte query. De namen van de attributen komen dus overeen met het type van het object.

Wanneer een attribuut wordt geselecteerd is het de bedoeling dat er aan de rechterkant van het scherm informatie te zien is over dat onderwerp. (Op de afbeelding hieronder is te zien hoe deze informatie er uit moet zien)

![details](https://user-images.githubusercontent.com/45428822/67988093-4acb2300-fc2f-11e9-996b-f00389b899e3.png)

Er waren 2 aspecten waar ik moeite mee had om op te lossen:

1. Hoe laat ik in Angular de code pas uitvoeren wanneer ik op de button klik
2. Hoe zorg ik dat ik alleen maar data laat zien dat overeenkomt met het type van het attribuut

### Mijn oplossing 
1. Ik was eerst de logica aan het schrijven in de constructor van het Typescript bestand. Na veel lezen en zoeken op het internet heb ik in de documentatie van Angular informatie gevonden over [lifecycle hooks](https://angular.io/guide/lifecycle-hooks). Ik las hier dat ik naast o.a `ngOnInit()` ook de optie heb om `ngOnChanges()` te gebruiken. De code hierin wordt uitgevoerd wanneer er een verandering plaats vindt.

2. Om de objecten overeen te laten komen met het type van het attribute heb ik de volgende for loop geschreven:

`for(let i = 0; i < this.resultsList.length; i++ ){
      if (this.resultsList[i].type.value === this.attribute) {
        this.resultMatch = this.resultsList[i];
      }
    }`

Als eerst looped ik met deze for loop over objecten die ik binnen heb gehaald met mijn query. Deze array van objecten heet `resultList`. Vervolgens check ik met een if statement of de `type.value` dat in ieder object zit het zelfde is als het attribute. Wanneer dit het geval is plaats ik alle objecten met de correcte value in een variabele genaamd `resultMatch`