[Algolia Webcrawler](https://apify.com/jancurn/algolia-webcrawler?fpr=data)

Crawls a website using one or more sitemaps and imports the data
to [Algolia](https://www.algolia.com) search index. The text content is identified using
simple CSS selectors.

The actor simply runs the
[algolia-webcrawler](https://www.npmjs.com/package/algolia-webcrawler)
NPM package on the Apify cloud, so that you don't need to deploy it yourself.
You can run it easily using API or scheduler.

On input, the actor accepts a JSON configuration
required by algolia-webcrawler.
For details, see
[https://www.npmjs.com/package/algolia-webcrawler#configuration-options](https://www.npmjs.com/package/algolia-webcrawler#configuration-options)