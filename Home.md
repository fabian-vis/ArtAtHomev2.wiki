Ik ben vrij nieuw met alles wat met node.js te maken heeft. Daardoor is het wat lastiger om overal in te komen maar ik heb er vertrouwen in dat het gaat lukken.

## Dag 1:

Dag 1 stond in het teken van eerste dingen uitzoeken. Ik heb mijn rijksmuseum app in mijn nieuwe project gezet. Daarna heb ik nog even wat gerefactored want mijn code was wat outdated. Daarna ben ik begonnen met de eerste opdrachten. Ik heb node geïnstalleerd op mijn computer en een package.json bestand aan gemaakt. Daarna heb ik de eerste verbinding gemaakt. Daarna heb ik express geïnstalleerd en opnieuw verbinding gemaakt. Vervolgens heb ik mijn code opgebouwd waarmee ik met request verbinding maak met de api (ipv met getData in javascript). Dit was aardig wat refactoren van mijn code ook omdat ik met EJS besloot te gaan werken. Maar uiteindelijk is het gelukt.

Het renderen van de data doormiddel van EJS:

```javascript
          <section>
            <% data.map((kunst) => {
                const img = kunst.webImage.url.slice(0, -3)+"=s1000"
                    %>
            <article>
                <a href="#kunst/<%= kunst.id %>">
                    <p><%= kunst.title %></p>
                    <p><%= kunst.principalOrFirstMaker %></p>
                    <img src="<%= img %>">
                </a>
            </article>
            <% }) %>
        </section>
```

Connectie maken met de API via Node en request:

```javascript 
app.use(express.static('public'));

// Create a home route
app.get('/', (req, res) => {
    // Send a plain string using res.send();
    request('https://www.rijksmuseum.nl/api/nl/collection?key=8op6V3T9', {
        json: true
    }, (err, requestRes, json) => {
        if (err) {
            // We got an error
            res.send(err);
        } else {
            // console.log(json)
            // Render the page using the 'posts' view and our body data
            res.render('index', {
                pageTitle: 'Art Museum', // We use this for the page title, see views/partials/head.ejs
                data: json.artObjects
            });
        }
    });
});

```

## Dag 2

Ik had in eerste instantie gewerkt met een NPM Package genaamd request maar na de uitleg van Justus in de ochtend ben ik overgestapt naar node-fetch. Dit betekende wel dat ik mijn api fetch moest aanpassen:

```javascript
app.get('/', (req, res) => {
    fetch(`https://www.rijksmuseum.nl/api/nl/collection?key=${API_KEY}`)
        .then(async response => {
            const artWorks = await response.json()
            res.render('index', {
                pageTitle: 'ArtAtHomev2', // We use this for the page title, see views/partials/head.ejs
                data: artWorks.artObjects
            });
        })
})
```
Daarna ben ik gaan kijken naar een detail pagina want deze had ik nog niet toegevoegd. Ik heb een nieuw bestand aangemaakt genaamd detail.ejs. Ik moest daarom dus ook een nieuwe app.get aanmaken voor een specifieke id. Ook moest ik de bepaalde id eruit filteren omdat ik anders alsnog alle titels toonde op de id pagina.

```javascript

app.get('/kunst/:id', (req, res) => {
    fetch(`https://www.rijksmuseum.nl/api/nl/collection?key=${API_KEY}`)
        .then(async response => {
            const artWorks = await response.json()
            const result = artWorks.artObjects.filter((item) => item.id === req.params.id)
            res.render('detail', {
                pageTitle: `Kunstwerk: ${req.params.id}`,
                data: result
            })
        })
        .catch(err => res.send(err))
})
```

Nu moet ik gaan uitzoeken hoe ik mijn zoekfunctie werkend kan laten maken.

## Dag 3

Dag drie stond voornamelijk in het teken het refactoren van de search function. Mijn oude zoek functie werkte helemaal niet meer dus ik moest de functie helemaal opnieuw schrijven. Aller eerst moest ik mijn input field opnieuw aanpassen. Dit heb ik zo gedaan:

```html
<form method="get" action="/search" class="input">
        <img class="search-icon" src="img/zoekicoontje.png" alt="Zoekicoon">
        <input type="search" name="query" placeholder="Zoek op schilderij of artiest">
        <img class="kruisje" src="img/cross.png" alt="kruis">
    </form>
```

Ik heb de methode GET toegevoegd en de action /search. vervolgens heb ik in app.js dit gedaan:

```javascript
app.get('/search', (req, res) => {
    const searchValue = req.query.query
    fetch(`https://www.rijksmuseum.nl/api/nl/collection?key=${API_KEY}&q=${searchValue}&ps=${artLength}&imgonly=true`)
        .then(async (response) => {
            const artWorks = await response.json();
            res.render("index", {
                pageTitle: 'Results for ' + searchValue,
                data: artWorks.artObjects,
            });
        })
        .catch((err) => res.send(err));
})
```

hier gebruik ik de app.gett('/search') function om de url opnieuw te fetchen met req.query.query. ree.query.query is een object wat je kan meegeven uit de API.

## Dag 4

Dag 4 stond in het teken van het aan de praat krijgen van de service worker. Met behulp van het college van declan en de examples ben ik eruit gekomen. Ook is het mij gelukt om een offline pagina te renderen en html css en images te cachen.

```javascript



