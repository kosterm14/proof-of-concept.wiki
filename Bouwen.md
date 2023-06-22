* [GraphQL](https://github.com/kosterm14/proof-of-concept/wiki/Bouwen#graphql)
* [Playground](https://github.com/kosterm14/proof-of-concept/wiki/Bouwen#playground)
* [Javascript](https://github.com/kosterm14/proof-of-concept/wiki/Bouwen#javascript)
* Zoekbalk

## GraphQL

De Voorhoede heeft ervoor gekozen om gebruik te maken van GraphQL in plaats van een REST API. Dit omdat het specifieker is.

GraphQL is een querytaal waarmee over meerdere API's (application programming interfaces) tegelijk gezocht en gewerkt kan worden. Deze taal zorgt ervoor dat clients precies de gegevens krijgen waar ze om vragen en niet meer dan dat.

Wij hebben op deze opleiding alleen gewerkt met REST. Hierdoor moest ik een hele nieuwe manier gaan leren om data op te halen uit een database.

## Playground

We maken gebruik van een sandbox om de query code in te schrijven. Deze sandbox is [hier](https://studio.apollographql.com/sandbox/explorer) te vinden.

<img src= "https://github.com/kosterm14/proof-of-concept/assets/61830362/27451282-6c4a-4ed4-9734-fcac7a940de2" width= 700px>

Ik heb de onderstaande code die we kregen van de opdrachtgever in de playground gezet om zo de titles van de blogposts te krijgen.

![image](https://github.com/kosterm14/proof-of-concept/assets/61830362/b777b70b-27af-4cc5-a5b9-2d7e81e7ecae)

<img src= "https://github.com/kosterm14/proof-of-concept/assets/61830362/5294f104-d8be-491a-ac70-bb8b3d6d05c0" width= 700px>

Met bovenstaande code zoek je naar alle blogposts. Je geeft aan dat je alleen de titles van die blogposts nodig hebt en zet er dan een filter op zodat je alleen blogposts terug krijgt die de query bevatten.

![image](https://github.com/kosterm14/proof-of-concept/assets/61830362/45439f04-8c0f-4635-86b9-50a4505faaa1)

Deze query wordt hier aangegeven. Ik heb "html and css" als query dus ik zal alleen blogposts terugkrijgen die deze tekst bevatten.

![image](https://github.com/kosterm14/proof-of-concept/assets/61830362/c0c336e5-4dd6-4718-a139-27678176bf07)

Dit is wat je terug krijgt van de playground. De titles van alle blogposts die de tekst "html and css" bevatten.

## Javascript
``` js
function performAutocompleteSearch(query) {
    const queryData = `
    query BlogpostSearch($query: String!) {
      allBlogPosts(filter: {title: {matches: {pattern: $query}}}) {
        title
      }
    }
  `;

    const variables = {
        query: query
    };

    fetch('https://graphql.datocms.com/', {
        method: 'POST',
        headers: {
            Authorization: 'Bearer 10a0ae10c2d6418c1acd4346de9329',
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({
            query: queryData,
            variables: variables,
        })
    })
        .then(response => response.json())
        .then(data => {
            const blogPosts = data.data.allBlogPosts;
            const htmlContent = blogPosts.map(blogPost => {
                const title = blogPost.title;
                const query = searchInput.value.trim();
                const regex = new RegExp(query, 'gi');
                const highlightedTitle = title.replace(regex, match => `<strong>${match}</strong>`);
                return `<li>${highlightedTitle}</li>`;
            }).join('');
            blogPostsContainer.innerHTML = htmlContent;
            searchResults.textContent = `Showing search results for: ${query}`;
        })
        .catch(error => {
            console.error('Error fetching GraphQL data:', error);
        });
}
```

``` css
strong {
    color: var(--blue);
}
```

De bovenstaande JavaScript gebruikt de query code uit de playground om de juiste blogposts te vinden. De query match van het vorige voorbeeld "html and css" is hier vervangen met de query uit het inputveld van de zoekbalk. Dit zorgt er dus voor dat er alleen blogposts getoont worden die matchen met wat de gebruiker getypt heeft in de zoekbalk. De karakters die matchen met de data uit de API worden dikgedrukt weergegeven en krijgen de kleur blauw.

``` js
searchInput.addEventListener('input', handleSearchInput);

function handleSearchInput() {
    const query = searchInput.value.trim();

    if (query.length >= 4) {
        // Perform autocomplete search
        performAutocompleteSearch(query);
    } else {
        // Clear search results if query length is less than 4
        clearSearchResults();
    }
}

function clearSearchResults() {
    blogPostsContainer.innerHTML = '34 Blogs by 7 Authors';
    searchResults.textContent = '';
}
```

Deze code zorgt ervoor dat er pas begonnen wordt met data uit de API halen als er minimaal 4 karakters in de query zitten. Dit heb ik gedaan omdat de opdrachtgever hierom vroeg.

## Zoekbalk