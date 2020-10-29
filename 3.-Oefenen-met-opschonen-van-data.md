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

## opschonen data

https://stackoverflow.com/questions/5963182/how-to-remove-spaces-from-a-string-using-javascript
https://www.npmjs.com/package/rgb-hex

```js
let kleurOgen = require('../kleurOgen.json');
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

### code ingekort en uitgebreid
Ik heb de code nu uitgebreid met een functie die kleurnamen herkent en deze omzet naar een hex, en het ontbreken van een hash wordt opgelost, de hash moet altijd richting het einde, na de rgb en naam correcties.
```js
let kleurOgen = require('../kleurOgen.json');
const rgbHex = require('rgb-hex');

//nieuwe array om originele array bewaard te houden
let kleurOgenArray = [];
kleurOgen.forEach((kleur, index) => {
    let nieuweKleur = kleur.KleurOgen

    //verwijder spaties
    nieuweKleur = nieuweKleur.replace(/\s/g, '')

    //maak een hex van rgb kleuren (gefilterd op de komma in rgb)
    if (nieuweKleur.includes(',')) {
        nieuweKleur = `#${rgbHex(nieuweKleur)}`
    }

    nieuweKleur = nieuweKleur.toLowerCase();

    //kleurnamen naar hexcode
    if (nameToHex(nieuweKleur)) {
        nieuweKleur = nameToHex(nieuweKleur)
    }

    //voeg hash toe wanneer deze ontbreekt (ALTIJD LAATSTE FUNCTIE)
    if (nieuweKleur[0] != '#') {
        nieuweKleur = '#' + nieuweKleur
    }

    kleurOgenArray.push({
        'student': index,
        'kleurOgen': nieuweKleur
    })

})



console.log(kleurOgenArray)

//check op kleurnamen en return bijhorende CSS hex
function nameToHex(name) {
    if (name == "blauw") {
        return "#0000FF"
    } else if (name == 'groen') {
        return "#008000"
    } else if (name == 'bruin') {
        return "#A52A2A"
    } else if (name == 'lichtblauw') {
        return "#ADD8E6"
    }
    return false;
}
```

Alle kleuren zijn nu bruikbaar.
Een volgende stap is nu om de code bruikbaar te maken voor andere kleurkolommen. Ik ga dit denk ik doen door een functie te maken van de foreach loop, die ik uitvoer op de array, waarbij de array meegegeven wordt als parameter.

### functie met parameter
```js
let kleurOgen = require('../kleurOgen.json')
let favorieteKleuren = require('../favorieteKleuren.json')
const rgbHex = require('rgb-hex')

//nieuwe array om originele array bewaard te houden
let kleurOgenArray = [];
cleanColorData(kleurOgen, "KleurOgen")
console.log(kleurOgenArray)

let favorieteKleurArray = []
cleanColorData(favorieteKleuren, "Lievelingskleur")
console.log(favorieteKleurArray)

function cleanColorData(array, objectNaam) {
    array.forEach((kleur, index) => {

        let nieuweKleur = kleur[objectNaam]

        //verwijder spaties
        nieuweKleur = nieuweKleur.replace(/\s/g, '')

        //maak een hex van rgb kleuren (gefilterd op de komma in rgb)
        if (nieuweKleur.includes(',')) {
            nieuweKleur = `#${rgbHex(nieuweKleur)}`
        }

        nieuweKleur = nieuweKleur.toLowerCase();

        //kleurnamen naar hexcode
        if (nameToHex(nieuweKleur)) {
            nieuweKleur = nameToHex(nieuweKleur)
        }

        //voeg hash toe wanneer deze ontbreekt (ALTIJD LAATSTE FUNCTIE)
        if (nieuweKleur[0] != '#') {
            nieuweKleur = '#' + nieuweKleur
        }

        if (objectNaam == "KleurOgen") {
            kleurOgenArray.push({
                'student': index,
                'kleurOgen': nieuweKleur
            })
        } else if (objectNaam == "Lievelingskleur") {
            favorieteKleurArray.push({
                'student': index,
                'favorieteKleur': nieuweKleur
            })
        }

    })
}

//check op kleurnamen en return bijhorende CSS hex
function nameToHex(name) {
    if (name == "blauw") {
        return "#0000FF"
    } else if (name == 'groen') {
        return "#008000"
    } else if (name == 'bruin') {
        return "#A52A2A"
    } else if (name == 'lichtblauw') {
        return "#ADD8E6"
    }
    return false;
}
```

nog steeds niet helemaal tevreden, omdat je de else if nog steeds handmatig moet aanvullen voor andere arrays bij meerdere .json's.
Ik ga problemen dit op te lossen, en daarnaast van de functie een return functie te maken, zodat deze een gevulde array returned ipv een array aanpast buiten de functie. 

Hier heb ik bovenstaand probleem opgelost met het gebruik van een return en heb ik nog een stukje code als losstaande functie geschreven.

### functie zonder bijwerkingen

```js
let kleurOgen = require('../kleurOgen.json')
let favorieteKleuren = require('../favorieteKleuren.json')
const rgbHex = require('rgb-hex')

let kleurOgenArray = cleanColorData(kleurOgen, "KleurOgen")
console.log("kleur ogen: \n", kleurOgenArray)

let favorieteKleurArray = cleanColorData(favorieteKleuren, "Lievelingskleur")
console.log("favoriete kleuren: \n", favorieteKleurArray)

//functie declaraties
function cleanColorData(array, objectNaam) {
    let kleurenArray = [];

    //loop door elk object in de array
    array.forEach((kleur, index) => {
        let nieuweKleur = kleur[objectNaam]

        //verwijder spaties
        nieuweKleur = nieuweKleur
            .toLowerCase()
            .replace(/\s/g, '')
            .replace(".", "")
            .replace("/", "")

        //maak een hex van rgb kleuren (gefilterd op de komma in rgb)
        if (nieuweKleur.includes(',')) {
            nieuweKleur = `#${rgbHex(nieuweKleur)}`
        }
        //kleurnamen naar hexcode
        if (nameToHex(nieuweKleur)) {
            nieuweKleur = nameToHex(nieuweKleur)
        }

        nieuweKleur = addHash(nieuweKleur)

        //maak wit en zwart voor alle rijen gelijk
        if (nieuweKleur === '#fff') {
            nieuweKleur = '#ffffff'
        } else if (nieuweKleur === '#000') {
            nieuweKleur = '#000000'
        }

        kleurenArray.push({
            'student': index,
            'kleurOgen': nieuweKleur
        })
    })
    return kleurenArray;
}

//check op kleurnamen en return bijhorende CSS hex
function nameToHex(name) {
    if (name == "blauw") {
        return "#0000FF"
    } else if (name == 'groen' || name == 'legergroen') {
        return "#008000"
    } else if (name == 'bruin') {
        return "#A52A2A"
    } else if (name == 'lichtblauw') {
        return "#ADD8E6"
    } else if (name == 'geel') {
        return "#FFFF00"
    } else if (name == 'rood') {
        return "#FF0000"
    } else if (name == 'zwart') {
        return "#000000"
    } else if (name == 'grijs' || name == 'staal') {
        return "#808080"
    }
    return false;
}

//voeg hash toe wanneer deze ontbreekt
function addHash(kleur) {
    if (kleur[0] != '#') {
        kleur = '#' + kleur

        if (kleur === '#') {
            kleur = null
        }
    }
    return kleur;
}
```

Volgende stap is nu om de code leesbaarder te maken door van de 'else if' statements af te komen, na een vraag aan Robert hoe dit netter kan kwam hij met een object waar de color codes en namen in staan, en  deze vervolgens te checken in een loop. Het object kan ik ook importeren vanuit een ander bestand, zodat het kleurOgen.js bestand schoon blijft. 

## Vervangen 'else if' statement
```js
const kleurOgen = require('../kleurOgen.json')
const favorieteKleuren = require('../favorieteKleuren.json')
const kleurCodes = require('./colorCodes.js')
const rgbHex = require('rgb-hex')


const kleurOgenArray = cleanColorData(kleurOgen, "KleurOgen")
console.log("kleur ogen: \n", kleurOgenArray)

const favorieteKleurArray = cleanColorData(favorieteKleuren, "Lievelingskleur")
console.log("favoriete kleuren: \n", favorieteKleurArray)

//functie declaraties
function cleanColorData(array, objectNaam) {
    let kleurenArray = [];

    //loop door elk object in de array
    array.forEach((kleur, index) => {
        let nieuweKleur = kleur[objectNaam]

        //verwijder ongewenste tekens
        nieuweKleur = nieuweKleur
            .toLowerCase()
            .replace(/\s/g, '')
            .replace(".", "")
            .replace("/", "")

        //maak een hex van rgb kleuren (gefilterd op de komma in rgb)
        if (nieuweKleur.includes(',')) {
            nieuweKleur = `#${rgbHex(nieuweKleur)}`
        }
        //kleurnamen naar hexcode
        if (nameToHex(nieuweKleur)) {
            nieuweKleur = nameToHex(nieuweKleur)
        }

        nieuweKleur = addHash(nieuweKleur)

        //maak wit en zwart voor alle rijen gelijk
        if (nieuweKleur === '#fff') {
            nieuweKleur = '#ffffff'
        } else if (nieuweKleur === '#000') {
            nieuweKleur = '#000000'
        }

        kleurenArray.push({
            'student': index,
            'kleurOgen': nieuweKleur
        })
    })
    return kleurenArray;
}

//check op kleurnamen en return bijhorende CSS hex
function nameToHex(name) {
    for (kleur of kleurCodes) {
        if (name == kleur.naam) {
            return kleur.kleurCode
        }
    }
    return false;
}

//voeg hash toe wanneer deze ontbreekt
function addHash(kleur) {
    if (kleur[0] != '#') {
        kleur = '#' + kleur

        if (kleur === '#') {
            kleur = null
        }
    }
    return kleur;
}
```

Ook wil ik nog een test toevoegen of de kleur daadwerkelijk een valide kleur is. 

Op stackoverflow heb ik regex gevonden die kan checken of de characters van een String die van een hex color matchen, doormidden van de test() method.
https://stackoverflow.com/questions/8027423/how-to-check-if-a-string-is-a-valid-hex-color-representation/8027444
https://www.w3schools.com/jsref/jsref_regexp_test.asp
`/^#[0-9A-F]{6}$/i.test('#AABBCC') // true`

```js 

 if (validateHex(nieuweKleur)) {
            kleurenArray.push({
                'student': index,
                'kleurOgen': nieuweKleur
            })
        }

function validateHex(kleur) {
    return /^#[0-9A-F]{6}$/i.test(kleur)
}
```

Vervolgens wilde ik het stukje code dat 3 charachter codes naar 6 om zet, uitbreidbaar maken, in dit geval is het enkel zwart en wit.

## Toevoegen aan de dom + kleur op contrast
Ik wilde voor mezelf de kleuren allemaal toevoegen aan de dom, zodat je een visualisatie heb van de kleuren die studenten hebben ingevuld. 
Hiervoor moest ik de dom kunnen raadplegen, daarom heb ik mijn code omgezet zodat ik geen node meer hoefte te gebruiken en gewoon bij een html document kan met mijn code. 
Daarnaast moest de kleur van het element aangepast worden naar wit/zwart ten opzichte van het contrast, hiervoor heb ik een formule gevonden op https://medium.com/@druchtie/contrast-calculator-with-yiq-5be69e55535c die de YIQ waarde berekent, een verdere uitleg over yiq heb ik van wikipedia gehaald: https://en.wikipedia.org/wiki/YIQ

```js
const kleurOgen = kleurOgenData
const favorieteKleuren = lievelingsKleuren
const kleurCodes = kleurObjecten;


// start functiechain
const kleurOgenArray = cleanColorData(kleurOgen, "KleurOgen")
const favorieteKleurArray = cleanColorData(favorieteKleuren, "Lievelingskleur")

// console.log("kleur ogen: \n", kleurOgenArray)
// console.log("favoriete kleuren: \n", favorieteKleurArray)
// console.log(`aantal rijen over: ${kleurOgenArray.length}`)
// console.log(`aantal rijen over: ${favorieteKleurArray.length}`)

//voegt de kleuren toe aan de dom (arry + propertynaam)
addToDoc(kleurOgenArray, "KleurOgen");
addToDoc(favorieteKleurArray, "Lievelingskleur")

//functie declaraties
function cleanColorData(array, objectNaam) {
    let kleurenArray = [];

    //loop door elk object in de array
    array.forEach((kleur, index) => {
        let nieuweKleur = kleur[objectNaam]

        //verwijder ongewenste tekens
        nieuweKleur = nieuweKleur
            .toLowerCase()
            .replace(/\s/g, '')
            .replace(".", "")
            .replace("/", "")

        //kleurnamen naar hexcode
        if (nameToHex(nieuweKleur)) {
            nieuweKleur = nameToHex(nieuweKleur)
        }

        //zet 3 charachter hex om naar 6
        nieuweKleur = hexThreeToSix(nieuweKleur)

        //voeg een hash toe aan alle kleuren wanneer deze ontbreekt plus alles in hoofdletters
        nieuweKleur = addHash(nieuweKleur)
        nieuweKleur = nieuweKleur.toUpperCase()

        //check of de kleur een valide kleur is en push de valide kleur naar de array
        if (validateHex(nieuweKleur)) {
            kleurenArray.push({
                'student': index + 1,
                [objectNaam]: nieuweKleur
            })
        }
    })
    return kleurenArray;
}

//check op kleurnamen en return bijhorende CSS hex
function nameToHex(name) {
    for (kleur of kleurCodes) {
        if (name == kleur.naam) {
            return kleur.kleurCode
        }
    }
    return false;
}

//voeg hash toe wanneer deze ontbreekt
function addHash(kleur) {
    if (kleur[0] != '#') {
        kleur = '#' + kleur
    }
    return kleur;
}

//check of het een valide kleur is
function validateHex(kleur) {
    return /^#[0-9A-F]{6}$/i.test(kleur)
}

//convert hash van 3 chars naar 6
function hexThreeToSix(kleur) {
    //verwijder hash wanneer aanwezig
    kleur = kleur.replace('#', '')

    //pas hex patroon toe op 3 char hex
    if (kleur.length == 3) {
        kleur = kleur[0] + kleur[0] + kleur[1] + kleur[1] + kleur[2] + kleur[2]
    }
    return kleur
}


//contrast calculator van https://medium.com/@druchtie/contrast-calculator-with-yiq-5be69e55535c
function getContrastYIQ(color) {
    color = color.replace('#', '')
    let r = parseInt(color.substr(0, 2), 16)
    let g = parseInt(color.substr(2, 2), 16)
    let b = parseInt(color.substr(4, 2), 16)
    let yiq = ((r * 299) + (g * 587) + (b * 114)) / 1000
    return yiq
}


//voegt de kleuren uit de array toe aan de dom
function addToDoc(array, kolomnaam) {
    //voeg div toe voor de container van de kleuren

    let container = document.createElement('div');
    let heading = document.createElement('h2')
    let headingTxt = document.createTextNode(kolomnaam);
    heading.appendChild(headingTxt);
    container.appendChild(heading)
    container.id = (kolomnaam)
    container.classList.add('color-container')

    //voeg toe bovenin de body
    document.getElementsByTagName('body')[0].insertBefore(container, document.body.firstChild)


    array.forEach(item => {
        //voeg per kleur een div toe aan de container
        let kleuren = document.getElementById(kolomnaam)
        var div = document.createElement('div')
        div.style.backgroundColor = item[kolomnaam]
        var par = document.createElement('p')
        var txt = document.createTextNode(item[kolomnaam])
        par.appendChild(txt)
        div.appendChild(par);
        kleuren.appendChild(div)

        //pas tekstkleur aan naar contrast
        if (getContrastYIQ(item[kolomnaam]) <= 128) {
            par.style.color = 'white'
        } else {
            par.style.color = 'black'

        }
    })
}
```

Nu wil ik de kleuren gaan sorteren van donker naar licht. Ik heb in mijn hoofd om dit met array.sort te gaan, op de YIQ waarde. ik weet niet zeker of de yiq waarde hier geschikt voor is, maar daar kom ik vanzelf achter :)

Dit is enigszins gelukt, het enige probleem is nu dat de functie die gebruikt wordt om YIQ waardes te bepalen geen rekening houdt met de daadwerkelijke kleur. Er wordt echt gekeken naar de intensitiet van de felheid, waardoor het er aestetisch gezien tof uit ziet, maar verschillende kleuren staan toch nog enigszins door elkaarheen. Voor nu vind ik het prima, maar misschien voor volgende week leuk om te kijken of ik rgb of hex kleuren daadwerkelijk kan sorteren.

## Array verwijzingen
Iets waar ik even mee vast zat is dat .sort() de oorspronkelijke array manipuleert, en het kopieren van een array is dus net iets lastiger dan verwacht. Ik probeerde eerst de array te kopieren in een andere variabele, maar met een normale verwijzing blijft deze verwijzing bestaan, waardoor de oorspronkelijke array nog steeds wordt aangepast. Allereerst heb ik dit opgelost met een foreach loop door simpelweg alle objecten naar een nieuwe lege array te pushen, maar ik was er van overtuigd dat dit beter en sneller moest kunnen.
Via https://www.samanthaming.com/tidbits/35-es6-way-to-clone-an-array/ ben ik op split gekomen [...], hiermee kan ik de array kopieren zonder de originele verwijzing. var nieuweArray = [...aray]

```js
const kleurOgen = kleurOgenData
const kleurOgenPropertyName = "KleurOgen"
const favorieteKleuren = lievelingsKleuren
const favorieteKleurenPorpertyName = "Lievelingskleur"
const kleurCodes = kleurObjecten;


// start functiechain
const favorieteKleurArray = cleanColorData(favorieteKleuren, "Lievelingskleur")
const kleurOgenArray = cleanColorData(kleurOgen, kleurOgenPropertyName)

//voegt de kleuren toe aan de dom (arry + propertynaam)


//sorteer arrays
let kleurOgenArraySorted = [...kleurOgenArray];
kleurOgenArraySorted.sort((a, b) => {
    return getContrastYIQ(a[kleurOgenPropertyName]) - getContrastYIQ(b[kleurOgenPropertyName])
})

let favorieteKleurArraySorted = [...favorieteKleurArray]
favorieteKleurArraySorted.sort((a, b) => {
    return getContrastYIQ(a[favorieteKleurenPorpertyName]) - getContrastYIQ(b[favorieteKleurenPorpertyName])
})


// addToDoc(kleurOgenArray, kleurOgenPropertyName);
addToDoc(favorieteKleurArraySorted, favorieteKleurenPorpertyName)
addToDoc(kleurOgenArraySorted, kleurOgenPropertyName);
// addToDoc(favorieteKleurArray, "Lievelingskleur")



//functie declaraties
function cleanColorData(array, objectNaam) {
    let kleurenArray = [];

    //loop door elk object in de array
    array.forEach((kleur, index) => {
        let nieuweKleur = kleur[objectNaam]

        //verwijder ongewenste tekens
        nieuweKleur = nieuweKleur
            .toLowerCase()
            .replace(/\s/g, '')
            .replace(".", "")
            .replace("/", "")

        //kleurnamen naar hexcode
        if (nameToHex(nieuweKleur)) {
            nieuweKleur = nameToHex(nieuweKleur)
        }

        //zet 3 charachter hex om naar 6
        nieuweKleur = hexThreeToSix(nieuweKleur)

        //voeg een hash toe aan alle kleuren wanneer deze ontbreekt plus alles in hoofdletters
        nieuweKleur = addHash(nieuweKleur)
        nieuweKleur = nieuweKleur.toUpperCase()

        //check of de kleur een valide kleur is en push de valide kleur naar de array
        if (validateHex(nieuweKleur)) {
            kleurenArray.push({
                'student': index + 1,
                [objectNaam]: nieuweKleur
            })
        }
    })
    return kleurenArray;
}

//check op kleurnamen en return bijhorende CSS hex
function nameToHex(name) {
    for (kleur of kleurCodes) {
        if (name == kleur.naam) {
            return kleur.kleurCode
        }
    }
    return false;
}

//voeg hash toe wanneer deze ontbreekt
function addHash(kleur) {
    if (kleur[0] != '#') {
        kleur = '#' + kleur
    }
    return kleur;
}

//check of het een valide kleur is
function validateHex(kleur) {
    return /^#[0-9A-F]{6}$/i.test(kleur)
}

//convert hash van 3 chars naar 6
function hexThreeToSix(kleur) {
    //verwijder hash wanneer aanwezig
    kleur = kleur.replace('#', '')

    //pas hex patroon toe op 3 char hex
    if (kleur.length == 3) {
        kleur = kleur[0] + kleur[0] + kleur[1] + kleur[1] + kleur[2] + kleur[2]
    }
    return kleur
}


//contrast calculator van https://medium.com/@druchtie/contrast-calculator-with-yiq-5be69e55535c
function getContrastYIQ(color) {
    color = color.replace('#', '')
    let r = parseInt(color.substr(0, 2), 16)
    let g = parseInt(color.substr(2, 2), 16)
    let b = parseInt(color.substr(4, 2), 16)
    let yiq = ((r * 299) + (g * 587) + (b * 114)) / 1000
    return yiq
}


//voegt de kleuren uit de array toe aan de dom
function addToDoc(array, kolomnaam) {
    //voeg div toe voor de container van de kleuren

    let container = document.createElement('div');
    let heading = document.createElement('h2')
    let headingTxt = document.createTextNode(kolomnaam);
    heading.appendChild(headingTxt);
    container.appendChild(heading)
    container.id = (kolomnaam)
    container.classList.add('color-container')

    //voeg toe bovenin de body
    document.getElementsByTagName('body')[0].insertBefore(container, document.body.firstChild)


    array.forEach(item => {
        //voeg per kleur een div toe aan de container
        let kleuren = document.getElementById(kolomnaam)
        var div = document.createElement('div')
        div.style.backgroundColor = item[kolomnaam]
        var par = document.createElement('p')
        var txt = document.createTextNode(item[kolomnaam])
        par.appendChild(txt)
        div.appendChild(par);
        kleuren.appendChild(div)

        //pas tekstkleur aan naar contrast
        if (getContrastYIQ(item[kolomnaam]) <= 128) {
            par.style.color = 'white'
        } else {
            par.style.color = 'black'

        }
    })
}
```

Nu nog maar even een functie maken van het sorteren van de array, voor de overzichtelijkheid
  
