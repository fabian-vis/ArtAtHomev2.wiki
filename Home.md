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
function isHtmlGetRequest(request) {
    return request.method === 'GET' && (request.headers.get('accept') !== null && request.headers.get('accept').indexOf('text/html') > -1);
}
```

```javascript
const CORE_CACHE_VERSION = 'v1'
const CORE_ASSETS = [
    '/offline',
    '/css/style.css',
    'manifest.json',
    '/img/Rijks.jpeg',
    '/img/zoekicoontje.png'
]
```

```javascript
else if (isHtmlGetRequest(event.request)) {
        console.log('html get request', event.request.url)
        // generic fallback
        event.respondWith(

            caches.open('html-cache')
            .then(cache => cache.match(event.request.url))
            .then(response => response ? response : fetchAndCache(event.request, 'html-cache'))
            .catch(e => {
                return caches.open(CORE_CACHE_VERSION)
                    .then(cache => cache.match('/offline'))
            })
        )
    }
```
## Dag 5 (Optimaliseren)

Ik heb in Chrome een lighthouse test gedaan met het volgende resultaat:
<img width="825" alt="Schermafbeelding 2022-04-05 om 11 40 11" src="https://user-images.githubusercontent.com/70572501/161725992-22ae3275-58a8-43bd-8cec-8568915addf4.png">

Toen ben ik gaan kijken waardoor mijn presentaties rond de 84 blijf hangen. De bottleneck is dat mijn background image op de header aardig traag laat zoals ook te zien is op de movie:

<img width="971" alt="Schermafbeelding 2022-04-05 om 11 42 03" src="https://user-images.githubusercontent.com/70572501/161726338-9460e778-daf3-42e3-86cf-6154f2b6f579.png">

<img width="299" alt="Schermafbeelding 2022-04-05 om 11 42 18" src="https://user-images.githubusercontent.com/70572501/161726389-38df0390-0239-4ee2-9b14-27d070da6c78.png">

Het duurt 2 seconde op langzaam 3g netwerk om de background image te laden. Wat ik nu dus wil gaan doen is de background image veranderen naar een image tag in de html zelf.

<img width="845" alt="Schermafbeelding 2022-04-05 om 12 13 48" src="https://user-images.githubusercontent.com/70572501/161732136-f006d9dd-f42e-45c5-8271-cd5d442c0b53.png">

Zoals je kunt zien is de prestatie van 84 naar 88 gegaan en het largest contentful paint ging van 1.8 naar 1.3 seconde. Dit is al een stap in de goede richting. Vervolgens probeerde ik de images van de api met srcset te serveren.

Ik heb het volgende gedaan: 

```javascript
 const img1000 = kunst.webImage.url.slice(0, -3)+"=s1000"
 const img750 = kunst.webImage.url.slice(0, -3)+"=s750"
 const img500 = kunst.webImage.url.slice(0, -3)+"=s500"
```
Ik heb 3 verschillende const aangemaakt die ik vervolgens aanroep bij de srcset:

```javascript
<img srcset="<%= img1000 %> 1000w,
<%= img750 %> 750w,
<%= img500 %> 500w" alt="foto van een schilderij">
```

De enige bottleneck nu nog is de Cumulative Layout Shift.
<img width="955" alt="Schermafbeelding 2022-04-05 om 13 07 07" src="https://user-images.githubusercontent.com/70572501/161740932-af83f7a9-a34a-4c1a-9ce1-fcc51afee3a8.png">

<img width="680" alt="Schermafbeelding 2022-04-05 om 13 07 19" src="https://user-images.githubusercontent.com/70572501/161740960-e7ebdb40-5313-4822-b9e1-bd3de1811a8d.png">

<img width="690" alt="Schermafbeelding 2022-04-05 om 13 09 07" src="https://user-images.githubusercontent.com/70572501/161741219-35af7580-c8a4-4939-8d04-aebdb977e6b1.png">

De reactie tijd van de server kan ik niet super veel aan veranderen maar wat ik wel kan doen is de images in het juiste formaat en in moderen indelingen aanpassen.

Op mobiel is mijn prestatie heel slecht. Dit ligt voornamelijk aan de largest content paint. Die is 6 seconde.

<img width="925" alt="Schermafbeelding 2022-04-05 om 13 14 17" src="https://user-images.githubusercontent.com/70572501/161742151-14e08296-ddcf-4f85-bb39-4116156b04b9.png">

Door alleen de background image weg te halen gaat de prestatie van 59 naar 100 en de largest content paint van 6s naar 1s. Ik ga dus de image in zijn totaal helemaal weghalen aangezien dit de prestatie enorm verbeterd.

<img width="825" alt="Schermafbeelding 2022-04-05 om 13 16 48" src="https://user-images.githubusercontent.com/70572501/161742688-4120e47e-4819-404a-b0a5-2881f0f9b03a.png">

Ook op desktop is mijn prestatie meteen naar 100 gegaan en de layout shift naar 0. Het ziet er wel is waar minder mooi uit maar het is in een prestatie opzicht een enorme verbetering.

<img width="789" alt="Schermafbeelding 2022-04-05 om 13 31 14" src="https://user-images.githubusercontent.com/70572501/161744740-da4c3074-016f-4543-b6f8-6a07af91fe3a.png">

