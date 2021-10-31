# DAG 6
Op dag 6 ging het over debuggen en refactoring. 
Wat ik erg interessant vond was vooral het **refactoring**, omdat Robert liet zien dat je, je code veel netter en overzichtelijker kan neerzetten terwijl je op hetzelfde moment niks veranderd aan de functionaliteit van je code. Ik vond dit best lastig te begrijpen omdat ik mijn code gewoon niet anders kon neerzetten hier heb ik wel nog feedback om gevraagd en daar ga ik later ook nog meer feedback om vragen. 

Het debuggen was best vanzelfsprekend VEEL CONSOLE LOGGEN!

Wat ik heb gedaan is mijn laatste stap voltooid voor dit stukje data. Mijn laatste stap was namelijk dat ik de objecten of profielen kan laten zien op mijn server en kan renderen op de front-end. Dit heb ik als volgt gedaan: 

```jsx
// ROUTES
app.get("/", (req, res) => {
  let colors = colorsInfo.colorInfo;
  res.render("index", {
    colors
  });
});
```
Doormiddel van express kan ik een server runnen locally vanaf mijn macbook. Ik heb de geïmporteerde variabele in mijn route aan een nieuwe variabele declared en laten renderen naast de index.ejs wat mijn homepagina is van de client-side. 

Daarna heb ik doormiddel van **ejs** een loop functie geschreven die voor elke kleur in "colors" een div aanmaakt. 
De data die ik wil laten zien toon ik door dieper in het object te kijken zo laat color.value de hex code zien van elke kleur. 
```jsx 
<div class="container">
    <% colors.forEach(function(color){ %>
    <div class="card" style="width: 18rem; background-color:<%= color.value %>;">
        <div class="card-body">
            <h5 class="card-title"><%= color.title %></h5>
            <p class="card-text"> COLOR NAME: <%= color.name %> </p>
            <p class="card-text"> HEX: <%= color.value %> </p>
        </div>
    </div>
    <% }); %>
</div>
```

Als allerlaatst heb ik alvast gepuzzeld met data verkrijgen van een externe api/bron. Ik wilde dit graag proberen voordat we er de volgende week mee aan de slag gingen. Dit resultaat gaf me alle data terug die ik nodig had. 

```jsx
async function petData() {
  await axios({
      url: "https://raw.githubusercontent.com/cmda-tt/course-21-22/main/tech-track-dataset.json",
      method: "GET",
    })
    .then((response) => {
      cleanData(response.data);
    })
    .catch(function (error) {
      console.log("ERROR:" + error);
    });
}
```
Ik heb hiervoor de package axios gebruikt waarmee je op een verfijnde manier api calls kan maken. 

Wat gebeurt er? 
1. Ik schrijf een synchrone functie die wacht op een response voordat de functie helemaal wordt uitgevoerd. 
2. Wanneer er een response is handle ik deze met de .then en heb ik een .catch geschreven om te kunnen zien als er iets fout gaat. 
3. De data die ik nodig heb, heb ik als parameter in de functie aanroeper gezet zodat het opschoon proces vanzelf in gang wordt gezet. 

### FEEDBACK
Als feedback heb ik meegekregen om nu weer een ander soort data schoon te maken en proberen om andere invalshoeken te zoeken.