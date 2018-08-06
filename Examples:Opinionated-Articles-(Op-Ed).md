To classify Op-Ed's, Opinionated Articles, or Articles that are biased with a point of view, or Opinions about a Topic, you can use https://schema.org/articleSection or just use https://schema.org/additionalType and do either of the following:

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
    "name": "Why I think Global Warning isn't that warm of an Idea"
}


{
    "@context": "http://schema.org",
    "@type": "Article",
    "additionalType":"https://www.wikidata.org/wiki/Q2602337",
    "author": "John Doe",
    "name": "Why I think Global Warning isn't that warm of an Idea"
} 
```

Some folks just classify very simply but with some ambiguity using a Text string and https://schema.org/genre :
```json
{
    "@context": "http://schema.org",
    "@type": "Article",
    "genre":"Op-Ed",
    "author": "John Doe",
    "name": "Why I think Global Warning isn't that warm of an Idea"
} 
```