To classify Op-Ed's, Opinionated Articles, or Articles that are biased with a point of view, or Opinions about a Topic, you can use any of the following:

1. Direct usage of https://pending.schema.org/OpinionNewsArticle
```json
{
    "@context": "http://schema.org",
    "@type": "OpinionNewsArticle",
    "author": "John Doe",
    "name": "Why I think Global Warming isn't that warm of an Idea"
}
```
2. Use articleSection
```json
{
    "@context": "http://schema.org",
    "@type": "Article",
    "articleSection": {
        "sameAs": "https://www.wikidata.org/wiki/Q2602337",
        "@type": "Text",
        "name": "Opinion Editorial"
    },
    "author": "John Doe",
    "name": "Why I think Global Warming isn't that warm of an Idea"
}
```
3. Use additionalType
```json
{
    "@context": "http://schema.org",
    "@type": "Article",
    "additionalType":"https://www.wikidata.org/wiki/Q2602337",
    "author": "John Doe",
    "name": "Why I think Global Warming isn't that warm of an Idea"
} 
```
4. Some folks just classify very simply but with some ambiguity using a Text string and https://schema.org/genre :
```json
{
    "@context": "http://schema.org",
    "@type": "Article",
    "genre":"Op-Ed",
    "author": "John Doe",
    "name": "Why I think Global Warming isn't that warm of an Idea"
} 
```