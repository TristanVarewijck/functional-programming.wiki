Op dag 4 was ik van plan om grootte stappen te maken mijn doel was om te zorgen dan de namen die worden omgezet in de "switch" nu worden omgezet naar hex codes. 

In de les hebben we het gehad over het opschonen van je code en welke tools daarvoor zijn. 
Ik heb op deze dag [Prettier](https://prettier.io/) geïnstalleerd. Dat zorgt ervoor dat veelvoorkomende patterns herkend worden en worden opgelost als je het per ongeluk vergeet toe te passen. 

Daarnaast heeft Robert ons laten zien wat *"chaining"* is en hoe een veelvoorkomende *"pattern"* eruit ziet bij functional programming. 
Dit vond ik erg interessant maar wel lastig te begrijpen, omdat mijn code er anders uit ziet maar toch wel werkt. Hier ga ik later zeker mee aan de slag. 

In de les ben ik verder gegaan met het proberen om mijn namen om te zetten naar HEX codes. Dit is gelukt! ik heb dit als volgt gedaan: 

```jsx 
 let colorInfo = [];
  newColors.forEach(colorName => {
    colorInfo.push(toHex.get(colorName))
  })
```

Om dit te laten lukken heb ik de package: **colornames** gebruikt deze package zet kleurnamen om in hex codes. 
Maar wat gebeurt er? 
1. Ik zorg er eerst voor dat er wordt gelooped over alle strings in de ``newColors`` array. 
2. Voor elke string in deze array wil ik dat de functie ``toHex()`` wordt toegepast. 
3. Als dit lukt wordt het gepushed naar de lege array: ``colorInfo``. 

Vervolgens wilde ik ervoor zorgen dat elke kleur zijn eigen "profiel" kreeg, ik heb dat om deze manier gedaan: 

```js
 for (let i = 0; i < colorInfo.length; i++) {
    colorInfo[i] = objects(colorInfo[i]);
  }

  function objects(obj) {
    return {
      title: "Eye Color",
      value: obj.value,
      name: obj.name
    }
  }
```
Wat gebeurt er? 
Voor het loopen heb ik de for-loop gebruikt, omdat dit een modernere loop methode bleek te zijn. 
Als eerst heb ik gelooped over alle elementen in de ``colorInfo`` array, ik heb meegegeven dat de loop pas stopt wanneer de maximale lengte van deze array is bereikt, dus hij stopt pas waneer dat zo is. Vervolgens zeg ik dat hij voor elk item / string in colorInfo een object maakt die wordt aangeroepen door de functie objects. Deze functie returned een object voor elke string in de array. 
1. Loopen over alle items in de array.
2. Voor elke string de functie objects uitvoeren.
3. De functie objects maakt een object voor elk array item. 

Als laatst wilde ik ervoor zorgen dat al deze objecten worden kunnen gerenderd in mijn local server hiervoor heb ik deze file als module gebruikt en alle object ge-exporteert naar de file waar mijn server wordt gestart. 

exporteren. 
_data.js_
```jsx
 exports.colorInfo = colorInfo;
};
```

importeren.
index.js
```jsx
const colorsInfo = require("./modules/color-data.js");
```




