## GraphQL

De Voorhoede heeft ervoor gekozen om gebruik te maken van GraphQL in plaats van een REST API. Dit omdat het specifieker is.

GraphQL is een querytaal waarmee over meerdere API's (application programming interfaces) tegelijk gezocht en gewerkt kan worden. Deze taal zorgt ervoor dat clients precies de gegevens krijgen waar ze om vragen en niet meer dan dat.

Wij hebben op deze opleiding alleen gewerkt met REST. Hierdoor moest ik een hele nieuwe manier gaan leren om data op te halen uit een database.

## Playground

We maken gebruik van een sandbox om de query code in te schrijven. Deze sandbox is [hier](https://studio.apollographql.com/sandbox/explorer) te vinden.

<img src= "https://github.com/kosterm14/proof-of-concept/assets/61830362/27451282-6c4a-4ed4-9734-fcac7a940de2" width= 700px>

![image](https://github.com/kosterm14/proof-of-concept/assets/61830362/b777b70b-27af-4cc5-a5b9-2d7e81e7ecae)

## Javascript
``` js
const query = `
    query BlogpostSearch($query: String!) {
        allBlogPosts (filter: { title: { matches: { pattern: $query } } } ) {
            title
        }
    }
`

const variables = {
    query: 'html and css'
}

fetch('https://graphql.datocms.com/', {
    method: 'POST',
    headers: {
        Authorization: '10a0ae10c2d6418c1acd4346de9329'
    },
    body: JSON.stringify({  
        query,
        variables,
    })
})

.then(response => response.json())
.then(data => {
    // Extract the blog post titles from the response
    const blogPosts = data.data.allBlogPosts;

    // Get the HTML element where you want to display the blog post titles
    const blogPostsContainer = document.getElementById('blogPosts-mobile');

    // Generate HTML content with the blog post titles
    const htmlContent = blogPosts.map(blogPost => `<p>${blogPost.title}</p>`).join('');

    // Update the HTML element with the generated content
    blogPostsContainer.innerHTML = htmlContent;
})
.catch(error => {
    console.error('Error fetching GraphQL data:', error);
});
```

``` html
<section class="blog">
        <p class="pblog" id="blogPosts-mobile"></p>
        <p>By Declan</p>
    </section>
```

## Mobile First
``` html
<section class="search">
        <label class="labelsearch" for="search">Search blogs</label>
        <input type="text" id="search" class="searchbar">
        <img class="searchimg" src="assets/search.svg" alt="Magnifying glass image">
    </section>

    <section class="yellowsearch"></section>

    <p class="psearch">34 Blogs by 7 Authors</p>

    <p class="pdate">Date</p>
    <section class="dates">
        <section class="date">
            <label class="labeldate" for="date">From</label>
            <input type="date" id="date" class="datebar">
        </section>

        <section class="date">
            <label class="labeldate" for="date">To</label>
            <input type="date" id="date" class="datebar">
        </section>
    </section>

    <section class="yellowdate"></section>
    <section class="yellowdate2"></section>

    <section class="author">
        <label class="labelauthor" for="author">Author(s)</label>
        <select class="authorbar" name="languages" id="author">
            <option>Pick an Author</option>
            <option value="author1">Author1</option>
            <option value="author2">Author2</option>
            <option value="author3">Author3</option>
        </select>
    </section>

    <section class="yellowauthor"></section>

    <section class="blogtitle">
        <img src="assets/pin.svg" alt="pin image">
        <p>Pinned blog</p>
    </section>

    <section class="blog">
        <p class="pblog">How to make your multilingual website suitable for RTL with only HTML and CSS</p>
        <p>By Declan</p>
    </section>

    <section class="yellowblog"></section>

    <button class="blogbutton">
        More blogs
    </button>

    <section class="yellowbutton"></section>

    </main>
    </body>
```

![image](https://github.com/kosterm14/proof-of-concept/assets/61830362/90c4208a-7094-4216-93bf-1b86613c3d84)


## Refactoring