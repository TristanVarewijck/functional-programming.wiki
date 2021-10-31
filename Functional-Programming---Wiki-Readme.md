# DAG 3
Op dag drie heb ik een grootte stap gezet in mijn code en begon het kwartje te vallen. 
We hebben het hier vooral gehad over de README en de wiki. Ik heb mijn wiki en readme gecloned van een vorige project uit block-tech en aangepast naar dit onderwerp )) 

Mijn readme heb ik voor nu gedeeld in: 
1. Description
2. Table of Contents
3. Install 
4. Features
5. Used Tools
6. Visuals
7. !important Files
8. Meta Data
9. License

Om mijn Readme een beetje op te leuken maak ik gebruik van [shields](https://shields.io/) 
waarmee je bepaalde statussen kan laten zien zoals: Wanneer er voor het laatst gecommit is.

Mijn Wiki heb ik gecloned en opgedeeld in 2 weken waarin ik elke dag een stukje kan schrijven over wat ik heb gedaan en wat we in het kort hebben besproken. Dit heb ik ingedeeld in de **_sidebar**. 

Na het opdelen van mijn README en WIKI ben ik verder gegaan met coderen. Ik liep erg vast maar kwam er in het laatste uur toch uit! 

In de code hieronder wilde ik ervoor zorgen dat elke kleur een nieuwe naam kreeg, oftewel de echte kleur benaming waarom ik dit wilde doen is omdat ik later deze kleuren wilde omzetten in de hex codes. Maar eerst moest ik er dus voorzorgen dat de namen veranderen. Dit heb ik met de code hieronder gedaan: 

```jsx
let newColors = [];
  cleanedColor.forEach(color => {
    newColors.push(changeIt(color))
  })

  function changeIt(cleanedColor) {
    switch (cleanedColor) {
      case 'Bruin':
        return 'sienna'
      case 'Blauw':
        return 'deepskyblue'
      case 'Grijs':
        return 'gray'
      case 'Groen':
        return 'green'
      case 'Donkerbruin':
        return 'saddlebrown'
      case 'Groen Grijs':
        return 'darkseagreen'
      case 'Groen Grijs':
        return 'darkseagreen'
      case 'Groen Blauw':
        return 'mediumaquamarine'
    }
  }
  console.log(newColors);
```
Wat gebeurt er? 
Met de ``forEach`` loop ga ik over alle strings heen in de ``cleanedColor`` **array**. Wanneer het switch systeem van toepassing is pushed hij de verandering in een nieuwe **array** genaamd ``newColors``. 

1. Loop over elk item heen. 
2. Pas op elk item het switch systeem toe door een functie aan te roepen. 
3. Push de ``case`` toe die matched aan het item, Zodat de nieuwe array alle goede namen bevat.



