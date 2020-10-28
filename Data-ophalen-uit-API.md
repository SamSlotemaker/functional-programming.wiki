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
Om promises beter te begrijpen heb ik de volgende video gekeken van WebDevSimplified: Geraadpleegd op 28 oktober, van https://www.youtube.com/watch?v=DHvZLI7Db8E
Hij legt hier uit hoe je Promises maakt, gebruikt met .then, .then. .all en .race, en hoe je callback functies ombouwd naar promises. Een zeer handige video voor iedereen die Promises nog niet zo goed begrijpt. 

## Data ophalen die ik wil gebruiken

Ik haal hier de data op uit de twee tabellen die ik wil gaan gebruiken en heb om te checken of mijn vorige code herbruikbaar was deze ook enigszins gefiltered en een beetje gesorteerd. Iets waar ik tegenaanliep was dat mijn request op de api maar 1000 items terugaf in de array. Jesse gaf mij de syntax en documentatie om de limiet aan te passen op een request (standaard 1000): $limit=x, waarin x het aantal items is. 
Geraadpleegd op 28 oktober, van https://dev.socrata.com/docs/paging.html

```js 
const geoVerkoopPuntenURL = 'https://opendata.rdw.nl/resource/cgqw-pfbp.json?$limit=10000'
const tariefdeelURL = 'https://opendata.rdw.nl/resource/534e-5vdg.json?$limit=10000'
const columnLocation = 'location'
const columnStepSizeFarePart = 'stepsizefarepart'
const columnAmountFarePart = 'amountfarepart'

//fetch geodata from selling points
getData(geoVerkoopPuntenURL)
    .then(response => response.json())
    .then(data => {
        const sellingPointLocatoins = filterArray(data, columnLocation)
    })
    .catch(error => {
        console.log('ooops:', error)
    })

//fetch tariefdeel API
getData(tariefdeelURL)
    .then(response => response.json())
    .then(data => {
        //filter arrays on columns
        const amountPerStep = filterArray(data, columnAmountFarePart)
        const stepSizeInMinutes = filterArray(data, columnStepSizeFarePart)
        //calculate price per hour for sellingpoints
        const pricePerHour = calculatePricePerHour(amountPerStep, stepSizeInMinutes)
        //sort from large to small
        const sortedPricePerHour = sortArrayLargeToSmall(pricePerHour)
        console.log(pricePerHour)
        console.log(sortedPricePerHour)

    })
    .catch(error => {
        console.log('ooops', error)

    })

console.log(pricePerHour)

//returns price per hour, given is a price per step, and time in minutes for the step
function calculatePricePerHour(stepSize, stepSizeInMinutes) {
    const pricePerHour = [];
    stepSizeInMinutes.forEach((step, index) => {
        pricePerHour.push(stepSize[index] / step * 60)
    })
    return pricePerHour
}

//returns sorted array from small to large numbers
function sortArraySmallToLarge(array) {
    //copy arrays to remove reference to original array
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

## Promise.all
Ik wil eigenlijk beide tabellen met elkaar kunnen combineren. Omdat de code asynchroon is en met promises werkt heb ik een manier nodig om deze samen te voegen. Ik doe dit momenteel met 2 verschillende get data functies, de getData() returned een Promise, waar ik op doorwerk met .then wanneer deze geresolved is. Alleen staan deze 2 momenteel los van elkaar, en heb ik een manier nodig om deze samen te voegen. Ik ga dit proberen te doen met Promise.all(), hiermee kan ik wachten tot beide promises geresolved zijn en daarop door werken.
Geraadpleegd op 28 oktober, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all

Ik heb dit geprobeerd te doen, maar ik kreeg het niet helemaal voor elkaar om een response te returnen met beide arrays, ik kreeg het enkel voor elkaar om te kiezen doormiddel van 1 return op bijvoorbeeld response[0]

```js 

Promise.all([verkoopPunten, tariefDeel]).then(response => {
    return response[0].json()
}).then(data => {
    console.log(data)
})
```

via medium.com heb ik een artikel gevonden die dit voor mij op wist te lossen, 
```js
Promise.all([verkoopPunten, tariefDeel]).then(res => {
    const responses = res.map(response => response.json())
    return Promise.all(responses)
}).then(data => {
    console.log(data)
})
```
Geraadpleegd op 28 oktober 2020, van https://medium.com/jeremy-gottfrieds-tech-blog/promise-all-a-helpful-tool-for-async-js-6cf8bf6ed2b7