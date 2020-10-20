# Oefenen met opschonen

Allereerst ben ik gaan kijken welke tabel ik wil gaan opschonen.
Ik heb gekozen voor de tabel van de oogkleur, deze heeft verschillende soorten problemen, die niet al te ingewikkeld zijn.

Ik heb de tabel in een apart excel bestand geexporteerd als csv, en via https://csvjson.com/csv2json geconverteerd naar een JSON bestand. 
Het JSON bestand heb ik in mijn repo gezet, en doormidden van een require() als array van objecten opgeslagen in mijn .js bestand. 
De require is een optie vanuit Node, ik gebruik dan ook node in de terminal om mijn code te console.loggen. 

Allereerst ben ik gaan kijken of ik de filter functies nog begrijp, dus ik ben dingen gaan proberen als 
`kleurOgenSchoon = kleurOgen.filter(kleur => {
    return kleur.KleurOgen.includes("#")
})`
Waarbij alle kleuren gereturned worden die een hash bevatten.

Vervolgens ben ik begonnen met het opschonen van de data. 

https://stackoverflow.com/questions/5963182/how-to-remove-spaces-from-a-string-using-javascript
https://www.npmjs.com/package/rgb-hex

```let kleurOgen = require('../kleurOgen.json');
const rgbHex = require('rgb-hex');

let kleurOgenArray = [];
kleurOgen.forEach(kleur => {
    let nieuweKleur = kleur.KleurOgen
    //verwijder spaties
    if (nieuweKleur.includes(' ')) {
        nieuweKleur = nieuweKleur.replace(/\s/g, '')
    }
    //maak een hex van rgb kleuren (gefilterd op de komma in rgb)
    if (nieuweKleur.includes(',')) {
        nieuweKleur = `#${rgbHex(nieuweKleur)}`
    }
    nieuweKleur = nieuweKleur.toLowerCase();
    kleurOgenArray.push(nieuweKleur)
})

console.log(kleurOgenArray)
```


In de huidige code verwijder ik nu de spaties die leerlingen perongeluk bij de hashes gezet hebben, en alle rgb kleuren (gefilterd op komma's, omdat een rgb format meestal bestaat uit '(xx, xx, xx,)') worden omgezet naar hex codes doormiddel van een npm pakket.

Voordat ik overige problemen aanpak wil ik kijken of ik de huidige code korter kan schrijven.
Allereerst kan het eerste if statement weg, omdat de replace op elke entry uitgevoerd kan worden. Er gebeurt simpel niets wanneer deze geen spatie bevat. Bij de rgbHex is de if wel nodig, omdat deze functie zou crashen op overige entries. 
