Ik heb het college van Laurens gevolgd met betrekking tot het connecten van een API aan mijn eigen code.

Ik heb mezelf eerst nog even ingelezen op: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch om fetch iets beter te begrijpen.


## Connectie maken
Vervolgens heb ik deze kleine code geschreven om de api te koppelen aan mijn script:

```js
getData('https://opendata.rdw.nl/resource/adw6-9hsg.json')
    .then(response => response.json())
    .then(data => console.log(data))

function getData(url) {
    return fetch(url)
}
``` 

Ik heb ook nog even getest wat er gebeurt wanneer je response.json() direct wil loggen in de eerste .then(), in dit geval krijg je de promise terug, met de status of deze promise fulfilled is. Wat ik hier uit begrijp is dat de volgende .then() uitgevoerd wordt wannner isfulfiled true is, hierdoor kun je de data die de response returned in de volgende .then() raadplegen. 

## functies schrijven op api data
Op de API data heb ik verschillende kleine functies geschreven, om te kijken of ik deze stof onderhand beheer
Ik heb gesorteerd van klein naar groot en andersom, om hiermee niet de originele array aan te passen heb ik ook een functie geschreven die een array kopieert. Het sorteren gebeurt op een gekopieerd array, waardoor de originele array onaangepast blijft. 

```js 
const specificatiesParkeergebied = 'https://opendata.rdw.nl/resource/b3us-f26s.json'
const columnCapacity = 'capacity'


getData(specificatiesParkeergebied)
    .then(response => response.json())
    .then(data => {
        const capacityArray = filterArray(data, columnCapacity)
        const sortedCapacity = sortArrayLargeToSmall(capacityArray)
        console.log(sortedCapacity)
        console.log(capacityArray)
    })


//returns sorted array from small to large numbers
function sortArraySmallToLarge(array) {
    let newArray = copyArray(array)
    return newArray.sort((a, b) => {
        return a - b
    })
}

//returns sorted array from large to small numbers
function sortArrayLargeToSmall(array) {
    let newArray = copyArray(array)
    return newArray.sort((a, b) => {
        return b - a
    })
}

//returns copy from given array
function copyArray(array) {
    let newArray = [...array]
    return newArray
}

//returns promise with data from given url
function getData(url) {
    return fetch(url)
}

//returns filtered array on given column
function filterArray(array, column) {
    return array.map(arrayItem => arrayItem[column])
}
```

## Pormises
Om promises beter te begrijpen heb ik de volgende video gekeken van WebDevSimplified: https://www.youtube.com/watch?v=DHvZLI7Db8E
Hij legt hier uit hoe je Promises maakt, gebruikt met .then, .then. .all en .race, en hoe je callback functies ombouwd naar promises. Een zeer handige video voor iedereen die Promises nog niet zo goed begrijpt. 
