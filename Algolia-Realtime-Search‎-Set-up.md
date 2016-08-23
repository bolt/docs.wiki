Algolia Realtime Search‎ Set-up
==============================

### How Does It Work
Based on a base URL and different docs versions, Algolia parse all pages in our documentation (based on the menu) and split them into different content sections. Each headline on a page (h1 - h4) is an extra section on that page which can be found via the search. The search use page titles, section titles and section content. The exact definitions can be found in the linked json file below.

### How is It Implemented Into The Documentation

It isn't more than a simple JS snipped at the end of the page.

```
<script type="text/javascript" src="https://cdn.jsdelivr.net/docsearch.js/1/docsearch.min.js"></script>
<script type="text/javascript"> docsearch({
    apiKey: '1b46aac18cdcead6090088f1994f7ea8',
    indexName: 'bolt',
    inputSelector: '#algolia-search',
    algoliaOptions: { 'facetFilters': [ "version:{{ version }}"] }
    });
</script>
```

The `version` twig variable has the same content as the version in the URL. Without that, the user would get results for all versions of the docs and not just for the one s/he is looking at.

### Parser Definitions
This file tells the parser which base urls, versions and html definitions to use. We can PR changes to it if needed.
https://github.com/algolia/docsearch-configs/blob/master/configs/bolt.json

### When We Change/Break Stuff

When we change stuff that breaks the parser, for example; HTML structure or new version format in the url, we can either PR changes to the linked definitions file above or mail to the address below.
Same thing when we add a new Bolt version to the docs.

### Contacts
I always wrote with the same guy but there might be others behind that mail address too
* Rémy-Christophe Schermesser <documentationsearch@algolia.com>