# DAG 2

Op dag 2 hebben we het gehad over node.js en over javascript in het algemeen.. Wat je ermee kunt en hoe dit ingezet kan worden om data schoon te maken. 

Ik heb besloten om in mijn project ook node te gebruiken omdat ik hier al enige ervaring mee heb door block-tech. 

Ik ben begonnen met het naar voren halen van de data van een specifieke vraag die ik later wil opschonen. Dit heb ik als volgt gedaan: 

```jsx
function getData() {
  //  all data
  let datas = data.map((data) => {
    return camelCase(data["Wat is je oogkleur?"]);
  }); 
```
Door deze code te runnen heb ik alle antwoorden van de vraag: Wat is je oogkleur?, naar voren gehaald en opgeslagen in een variabele.

Volgens ben ik bezig geweest met het schoonmaken van deze data, dit vond ik echt lastig en ben ik ook de hele dag mee bezig geweest maar het is uit eindelijk toch gelukt om een aantal "fouten" eruit te halen zodat ik een correcte dataset heb. 
```jsx
let cleanedColor = datas.map(
    (data) =>
    data.charAt(0).toUpperCase() +
    data
    .substring(1)
    .replace(/([A-Z])/g, " $1")
    .trim()
  )
````
De code hierboven zorgt ervoor dat elk antwoord met een hoofdletter begint en alle kleine letter weer achter het hoofdletter plakt. Vervolgens door ``.replace`` komt er een spatie voor elk 2e hoofdletter en worden streepjes verwijderd. Zodat er nette data overblijft. 

***Resultaat:*** 
```jsx
[
  'Bruin',       'Blauw',       'Groen',
  'Bruin',       'Bruin',       'Groen',
  'Bruin',       'Blauw',       'Bruin',
  'Donkerbruin', 'Bruin',       'Blauw',
  'Blauw',       'Blauw',       'Blauw',
  'Grijs',       'Blauw',       'Blauw',
  'Bruin',       'Blauw',       'Bruin',
  'Blauw',       'Blauw',       'Bruin',
  'Bruin',       'Groen Grijs', 'Groen Grijs',
  'Bruin',       'Groen Blauw', 'Blauw',
  'Blauw',       'Groen',       'Blauw',
  'Blauw'
]
```

