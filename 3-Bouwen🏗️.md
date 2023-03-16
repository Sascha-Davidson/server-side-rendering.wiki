## Nieuwe document maken
Ik wilde mijn nieuwe document maken door npm init te doen maar dit werken niet. Ik heb dingen geprobeerd met uitleg online maar ik kreeg niet de resultaat die ik wilde zo van het gemak en zodat ik verder kan werken heb ik een andere repositorie gekopieerd. Om deze manier kan ik verder werken, ik wil wel bij het volgende project het goed doen, maar dan ook dat iemand meekijkt.

## Mijn bouw ervaring
Ik heb mijn oude website deels geïmporteerd. Ik wilde onnodige/slechte dingen uit mijn code halen zoals font awesome. Ik heb veel last gehad dat mijn styling helemaal kapot is gegaan. Ik heb sommige dingen aangepast en dingen verwijdert die ik niet meer nodig heb. Bijvoorbeeld de sociaal media buttons, mijn eerste rede is omdat ze niet meer werken zonder font awesomeen de tweede is dat deze website een tool is en gebruikt word door de medewerkers van vervoerregio om uitleg te krijgen over wcag. Ik zie niet de nut waarom deze website linkjes moet hebben naar hun sociaal media of in ieder om het niet in hun header te plaatsen. Ik ben veel tijd kwijt geraakt aan de reparatie van mijn header.

## waardes veranderen
Ik heb ook dingen van mijn ontwerp aangepast. Ik heb bijvoorbeeld all mijn `px` & `rem` naar `em` veranderen. Werken met `em` is iets nieuws dat ik aan het doen ben. Ook om te testen of mijn `@media` daar ook op reageert. Ik heb mijn `:root font size` aangepast maar het veranderde niet mijn `@media breakpoints`. Ik kan niet vinden waarom dit is zo ik heb [Suus ten Voorde](https://github.com/solideagency) gevraagd. Ondanks dat Suus mij heeft geprobeerd te helpen is het ons niet gelukt waarom het niet werkt. Zo ik ben voor nu verder gaan werken omdat dit niet het belangrijkste is.

Een ander ding dat ik veranderd heb ik we waardes in mijn header. Ik wilde het dunner hebben zo ik heb de waardes aangepast en mee zitten spellen. Ook heb ik er een variable van gemaakt omdat het op meerdere plekken de waarden er bij of er afgeteld moet worden. Dit heb ik gedaan om snel de waardes te veranderen en als ik het aanpas ik het niet overal moet zoeken om het te laten werken.

## ## Mijn JS
Ik heb een route aangemaakt om te te kunnen navigeren tussen pagina's. Tijdens het laden van deze pagina's laat ik ze active en de api mee laden. Ik kies voor nu ervoor om de api alleen in de toolboard in te laden omdat dat ik het alleen daar nu gebruik. Ik geef ook een active state mee, deze zorgt er voor dat mijn nav items active zijn als je op de juiste pagina bent.

### JS bestend
```js
// Maak een route voor de index
app.get('/', function (req, res) {
  res.render('index', {active: '/'})
})

// Maak een route voor de toolboard
app.get('/toolboard', function (req, res) {
  res.render('toolboard', {api: data, active: '/toolboard'})
})

// Maak een route voor de contact
app.get('/contact', function (req, res) {
  res.render('contact', {api: data, active: '/contact'})
})
```

### Active nav
voor mijn active nav maak ik een `if statement`. Ik zegt als /, toolboard of contact gelijk is aan /, /toolboard of /contact word dan active zo niet-niet

```js
        <nav>
            <ul class="main-nav">
                <li><a href="/" <% if(active=="/" ) {%> class="active"<%}%> >Home</a></li>
                <li><a href="/toolboard"<% if(active=="/toolboard" ) {%> class="active"<%}%>>Het Toolboard</a></li>
                <li><a href="/contact"<% if(active=="/contact" ) {%> class="active"<%}%>>Contact</a></li>
                <li><button id="filter">Filter</button></li>

            </ul>
        </nav>
```

### Vraag de code op
Dit is de code die ik opvraag. Dit ging niet in een keer goed, maar gelukkig kon ik hulp krijgen van [Tom](https://github.com/tom-2810). Waar het fout ging is dat ik in een `forEach` een nieuwe naam geef en deze daaronder moet aanspreken en niet vanaf het begin. Hierdoor dacht ik dat alles dat logisch leek niet werkte, nu heb ik door wat ik doen en hoe ik deze lijst moet invullen.

De api is nog niet hellemaal goed ingevuld zo ik heb voor nu nog niet alles er in gezet. Ik heb met [Tom](https://github.com/tom-2810) overlegd wat er nog aangepast moet worden in de api en hoe we het zouden kunnen doen zodat het voor onze medestudenten die het op deze manier hebben niet kapot gaat. Nu nog met [Krijn Hoetmer](https://github.com/krijnhoetmer) overleggen of ik en [Tom](https://github.com/tom-2810) de api mogen aanpassen zodat we niet hoeven te wachten op hem.


```js
        <main>
            <section class="principe">

                <% api.principes.forEach(principe=> { %>
                    <section class="principe-box">
                        <h2><%- principe.titel %></h2>
                        <%- principe.beschrijving.html%>
                            <% principe.richtlijnen.forEach(richtlijn=> { %>

                                <details class="parent-details">
                                    <summary>
                                            <i class="fa-solid fa-caret-down"></i>
                                            <h3> <%- richtlijn.titel%>

                                            </h3>
                                    </summary>
                                    <div class="parent-details-content">
                                        <% richtlijn.succescriteria.forEach(succescritirum=> { %>

                                            <details class="child-details">
                                                <summary>
                                                    <div>
                                                        <i class="fa-solid fa-caret-down"></i>
                                                        <h4> <%- succescritirum.titel%>

                                                                </h3>
                                                    </div>
                                                    <label><input type="checkbox">
                                                        <i class="fa-solid fa-check"></i>
                                                    </label>
                                                </summary>
                                                <div class="child-details-content">

                                                    test
                                            </details>
                                            <%})%>
                                    </div>
                                </details>
                                <%})%>

                    </section>

                    <%})%>
            </section>
            <section class="side-bar">

            </section>
        </main>

```

## best praktisch bouwen
Het gebruik van `em`. Dit is handig om voor de responsieve/styling in de `@media`
