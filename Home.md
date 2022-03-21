Ik ben vrij nieuw met alles wat met node.js te maken heeft.
Dag 1:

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
