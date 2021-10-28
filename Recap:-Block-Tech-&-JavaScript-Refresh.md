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
