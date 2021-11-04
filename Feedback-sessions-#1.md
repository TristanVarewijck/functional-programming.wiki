# DAG 7

Op dag 7 wilde ik me graag focussen op chaining, ik wilde dit in de eerste 2 weken al doen maar daar had ik helaas niet echt de tijd voor want wilde ook weer niet achterlopen op andere onderwerpen vandaar dat ik dit op dag 7 wilde aankaarten.

Ik heb geprobeerd om een nieuwe methode toe te passen namelijk methode 1 uit de voorbeelden die Robert had laten zien in zijn live-coding. Ik wil namelijk een eigen pattern hebben die vaker kan gebruiken. 

De methode van Robert zag er zo uit: 
```jsx 
/* Ik gebruik een functie, de parseData() om alle data in te verwerken. */
function parseData() {
	/* Deze functie genereert een nieuwe Promise, dit zou ook gebeuren als je de dataset met een fetch() zou ophalen */
	return new Promise((resolve, reject) => {
		let dataSet = data;
		/* resolve stuurt de data naar de .then() onderin */
		resolve(dataSet);
	})
}

/* Utility functie om hoofdletters te verwijderen */
function removeCapitals(string) {
	/* Ik wil hem alleen op strings uitvoeren, dus kijk ik of de parameter ook echt een string is */
	if(typeof string === 'string') {
		return string.toLowerCase();
	} else {
		return string;
	}
}

/* Utility functie om vraagtekens te verwijderen */
function removeQuestionMarks(string) {
	if(typeof string === 'string') {
		return string.replaceAll('?', '');
	} else {
		return string;
	}
}

/* Utility functie om lege strings aan te passen */
function ifEmptyChangeToZero(string) {
	if(typeof string === 'string' && string.length < 1) {
		return "Geen antwoord";
	} else {
		return string
	}
}

/* Utility functie om strings te veranderen naar integers */
function convertStringToInt(string) {
	if(!isNaN(parseInt(string, 10))) {
		/* https://stackoverflow.com/questions/10398834/using-javascript-parseint-and-a-radix-parameter */
		return parseInt(string, 10)
	} else {
		return string;
	}
}

/* Methode 1, hiermee kun je losse items schoonmaken */
let results1 = removeCapitals(data[0]['Wat is je favoriete zuivelproduct?'])
let results2 = removeQuestionMarks(data[3]['Kaas is ook een zoogdier?'])
let results3 = ifEmptyChangeToZero(data[16]['Kies zelf of je deze vraag beantwoord.'])
```

Mijn Methode was geinspireerd op die van Robert, maar natuurlijk wel anders. Hier onder zie je mijn Chaining: 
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

      return cryptoCurrencies
    })
    .catch(function (err) {
      console.log(err);
    });
}

function getLastUpdated(cryptoCurrencies) {
  // .map() maakt een nieuwe, lege array aan
  return cryptoCurrencies.map((currency) => {
    currency.last_updated = currency.last_updated.slice(0, 19).replace("T", " UTC ");
    //  return currency, omdat de nieuwe array die map aanmaakt deze ook nodig heeft
    return currency;
  });
};

function getPercentage(cryptoCurrencies) {
  return cryptoCurrencies.map((currency) => {
    currency.price_change_percentage_24h_in_currency = (Math.round(currency.price_change_percentage_24h_in_currency * 100) / 100).toString();
    return currency
  });
};
```
Wat gebeurt er? 
1. In de async / await function word omstebeurt een functie aangeroepen en de data wordt mee gegeven in de functie waar hij aan kan gaan werken. 
2. De functie krijgt de data binnen en "maakt hem schoon". 
3. De functie stuurt de data weer terug naar boven door het te returnen. 
4. Boven in de functie word de "nieuwe data" vervangen door de "oude data"
6. Dit proces gebeurt meerdere keren totdat de data helemaal clean is. 



