#DAG 6

Op dag 6 hebben we het gehad over hoe je data kan binnen halen en hoe je dat doet wanneer je een externe API gebruikt. 

Ik heb dit wel eens eerder gedaan dus was er ook wel zeker van dat het mij zou gaan lukken toch was het wel interessant om te weten dat er meerdere manieren zijn en dat de manier die je kiest gebaseerd is op de voorkeur. 

De manieren van data binnen halen kwam naar voren in de college van Joost Faber hij heeft het hier over gehad dat wanneer je data binnen haalt op een externe manier dat je te maken krijgt met promises. 

De vier manieren die Joost liet zien waren. 
- xhr 
- fetch
- async / await 
- promise 

Dit was een super nuttig college ik heb vanuit deze college ook besloten om met async / await te gaan en daarbij heb ik gebruik gemaakt van de npm package "axios", hiermee kan je op een verfijnde manier get / post / put / delete requests maken. 

Wat ik in op school heb gedaan is hier dus aan gewerkt - hieronder zie je mijn manier van data binnen halen. 
```jsx
async function getData() {
  await axios(process.env.API_URL) // respones handlers and function callers
    .then(function (res) {
      let cryptoCurrencies = res.data;
      // cryptoCurrencies wordt overschreven door de nieuwe array die is gemaakt in de functie getlastupdated
      // 1.
      cryptoCurrencies = getLastUpdated(cryptoCurrencies);
      //  2.
      cryptoCurrencies = getPercentage(cryptoCurrencies);

      return cryptoCurrencies;
    })
    .catch(function (err) {
      console.log(err);
    });
}
```
Hoe werkt dit? 
1. Een asynchrone functie die wacht op de "await" voordat hij wordt uitgevoerd. 
2. De await zet de functie tot stop totdat het voldaan is, wanneer dit gebeurt wordt de data "gehandeld" in de .then()
3. De response van de api wordt opgeslagen in de parameter (res). 