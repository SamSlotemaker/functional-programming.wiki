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


