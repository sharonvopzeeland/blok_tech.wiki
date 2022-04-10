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
```

```

**JS**
```

```

## Bronnen
*
*
*
*
*
