# 👩‍💻 Javascript

### API
Als API heb ik een third party API gebruikt. Ik heb dit onderdeel flink lopen uit te stellen omdat ik er maar weinig van begreep. Het klonk makkelijk maar eraan beginnen was toch niet zo makkelijk. De API die ik gekozen heb is de [Country State City API](https://countrystatecity.in/). Ik wilde graag alle steden van Nederland als mogelijk hebben in mijn form maar om alles nou uit te typen vond ik te veel werk. Ik heb veel hulp gehad aan de student-assistenten (vooral Deanna) en Sonja. Samen met hun ben ik er uiteindelijk uitgekomen. 

Ik begon met de basis code die ik van de website gekregen had en het aanvragen van de API-KEy. Die kreeg ik na 2 dagen.

```javascript
var headers = new Headers();
headers.append("X-CSCAPI-KEY", "API_KEY");

var requestOptions = {
 method: 'GET',
 headers: headers,
 redirect: 'follow'
};

fetch("https://api.countrystatecity.in/v1/countries/IN/states/MH/cities", requestOptions)
.then(response => response.text())
.then(result => console.log(result))
.catch(error => console.log('error', error));
```
Het probleem met deze code is dat het al automatisch een Country en State aangaf, hier heb ik vaak overheen gelezen en kwam ik er niet uit. Blijkbaar betekent 'IN' India... Ook Sonja zag het niet maar toen ik er uiteindelijk achterkwam verliep het schrijven van de code veel sneller. 

Met Deanna heb ik de structuur opgezet, welke functies heb ik nodig? Wanneer moet ik .then gebruiken? Wanneer moet ik wat returnen? Toen dat gelukt was en ik het ook werkend kreeg, moest ik er alleen nog voor zorgen dat ik de States en Cities van Nederland kreeg. Je moet dan natuurlijk wel de API-URL aanpassen. Ik had naar een voorbeeld van Deanna gekeken die ze me had gestuurd en daar ben ik mee begonnen. Uiteindelijk het iets anders geschreven natuurlijk omdat ik dingen moest laten zien op basis van een keuze die de gebruiker moet maken. Hierbij heb ik hulp gekregen van Sonja om alle provincies op te halen en daarna de steden te laten zien. Toen dit allemaal gebeurd was en het werkte, was ik zo gelukkig! Het werkt!

De code:

**HTML**
```html
 <label for="city">Plaatsnaam:</label> 
 <!-- hier komt de API data in option tags te staan gebasseerd op welke provincie hierboven geselecteerd is -->
 <select name="city" id="city" disabled hidden>
 <!-- hier komen die option tags -->
 </select>
```

**JS**
```javascript
// code voor apiURL (https://codepen.io/deannabosschert/pen/BaLwVEd?editors=0010) van Deanna (student-assistent), ze heeft me erg geholpen in hoe ik moet fetchen en met de API url info kan ophalen

// code voor API documentation https://countrystatecity.in/docs/api/cities-by-state-country/ 
const apiKey = 'UU91cms3ODF1NjFNdjNDTVhVQ0ZoeElpNmRWZU5pS2VXRTlnZ0pPbA=='
const headers = new Headers();
headers.append('X-CSCAPI-KEY', apiKey);
const requestOptions = {
    method: 'get',
    headers: headers,
    redirect: 'follow'
};


// verwijder 'hidden' als js aanstaat, dit moet meteen gebeuren dus bovenaan
document.getElementById('city').removeAttribute('hidden');

// verander de steden naar de steden van de geselecteerde provincie
function changeValue(event) {
    console.log(event)
    
    // event.target.value selecteert de value van de geselecteerde provincie
    const pickedState = event.target.value
    document.getElementById('city').disabled = false

    // API URL 
    const beginURL = ' https://api.countrystatecity.in/v1'
    const country = 'NL'
    const state = pickedState
    const apiURL = `${beginURL}/countries/${country}/states/${state}/cities`
    
    //fetchen
    fetch(apiURL, requestOptions) // fetch data van API
        .then(response => response.json()) // verander de data in een JSON bestand
        .then(data => cleanData(data)) // stuur de data naar de functie cleanData
        .then(option => showInForm(option)) 
        .catch(error => console.log('error', error)); // als er een error is, stuur dat naar de console
}

// voer de functie uit op de goede plek
const province = document.getElementById('province');
console.log(province)
province.addEventListener('change', changeValue)

// maak een selectie van alle code die je kan ophalen naar alleen de naam van de steden met een map()
function cleanData(data) {
    console.log(data)
    const fieldApi = data.map(function (data) {
        const lessData = {
            city: data.name
        }
        return lessData
    })
    return fieldApi
}

// plaats de data van de API in een option tag die je hier aan maakt, maak het weer leeg als de gebruiker een andere provincie selecteerd
function showInForm(data) {
    const city = document.getElementById("city")
   
    city.innerHTML = ``

    return data.map(data => {
        city.innerHTML +=
        `
        <option value="">${data.city}</option>
        `
    })
}

```

## Bronnen
* [Codepen van Deanna](https://codepen.io/deannabosschert/pen/BaLwVEd?editors=0010)
* [Github documentatie van API ](https://github.com/dr5hn/countries-states-cities-database)
* [Documentatie API eigen site](https://countrystatecity.in/docs/api/cities-by-state-country/)
* [Nog een codepen van Deanna](https://codepen.io/deannabosschert/pen/BaLwVEd)

