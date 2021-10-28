## Dag 1

Op dag was het de introductie van het vak en gingen we een quiz invullen waaruit een dataset ontstond waar we later mee gaan werken. 
Verder was het de bedoeling dat we onze github gingen opzetten, ik heb dit gedaan via **Git**, zodat ik vanuit de terminal kon werken. 

**GitHub** - [https://github.com/TristanVarewijck/functional-programming](https://github.com/TristanVarewijck/functional-programming) <br>
**Dataset** - [https://github.com/cmda-tt/course-21-22/blob/main/tech-track-dataset.json](https://github.com/cmda-tt/course-21-22/blob/main/tech-track-dataset.json)

**Opschonen Dataset** (voorbeelden): 
Ik ging daarna kijken welke onenigheden in de dataset stonden en die opgeschoond konden worden. 

- Hoofdletters
- Spaties
- Datum: In cijfers of uitgeschreven
- Format
- Zinnen of korte antwoorden
- Komma's / geen komma's
- Lege cellen
- Weet niet / misschien / geen commentaar - soort antwoorden
- "onzin" antwoorden

**Data laten zien**
Om de data naar voren te halen heb ik 2 verschillende opties gebruikt de eerste met FETCH, later kwam ik erachter dat dit veel makkelijker kon doordat de data lokaal op je computer staan dus heb ik het gedaan door het simpelweg te "requiren". 

### fetch
```jsx
fetch("./data.json")
.then(res => res.json())
.then(data => console.log(data)
```

### require
```jsx
const data = require("../data.json");
```