## Eerste refactor

### Image element toegevoegd
Ik heb om te beginnen een image element toegevoegd eerst had ik namelijk een article met een img als background maar dit is toch minder toegankelijk

### Img width toegevoegd aan html
Ik heb de width van mijn img standaard aan html meegegeven zodat deze standaard een plek in de layout reserveert waardoor mijn hele layout nie verschuift wanneer iemand met een traag netwerk mijn pagina probeert te laden.

### Code

```html

<section class="home-content">
    <% items.forEach(function(item) { %>
        <a href="/detail/<%= item.id %>">
                <img class="home-items" src='https://fdnd-agency.directus.app/assets/<%= item.afbeelding %>' width="300" height="500">
        </a>
    <% }) %>
</section>

```

