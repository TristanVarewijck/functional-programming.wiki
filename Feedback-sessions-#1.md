# DAG 7

Op dag 7 ben ik echt bezig geweest met het daadwerkelijk schoonmaken van mijn data, ik wilde dit om een "chain" manier doen. 
Wat ik wilde opschonen was als volgt: 
1. De crypto groei verschillen wilde ik tonen als max 2 decimalen achter de komma
2. En de laatste update data wilde ik anders geschreven hebben inplaats van hoe het nu stond. 

Punt 1 heb ik als volgt gedaan: 
```jsx
function getPercentage(data) {
    data.forEach((data) => {
        newPercentages.push((Math.round(data * 100) / 100).toString().replace(" ", "$"));
  data.forEach((data) => {
    newPercentages.push(
      (Math.round(data * 100) / 100).toString()
    );
    // new percentage logger
    newPercentages.forEach((percentage) => {
      if (percentage < 0) {
        console.log(colors.red(percentage).toString());
      } else {
        console.log(color.green(percentage));
      }
    });

    console.log(newPercentages);

  });
}
```
Wat gebeurt er? 
1. Ik selecteer de data met een forEach loop die door de data heen loopt waardoor ik veranderingen kan maken "forEach" 
2. De nummers rond ik af op twee decimalen doormiddel van de expressions in de Math.round()
3. Vervolgens zet ik naar een String(), en push ik het naar een array.  


Punt 2.

```jsx
function getlastUpdated(data) {
  data.forEach((data) => {
    newLastUpdatedDates.push(
      data.slice(0, 19).replace("T", "  UTC: "));
  });
  console.log(newLastUpdatedDates);
}
```
Wat gebeurt er? 
1. Net als bij punt 1 loop ik over de data heen. 
2. Met de .slice() method knip ik de tekst uit die ik over wil houden. 
3. Met de .replace() method verfvang ik de letter T, met UTC: , omdat ik dat logischer vond. 





