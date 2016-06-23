The issue 280 started with the title's suggestion, *"Schema.org should have mappings to Wikidata terms where possible"*, but the simplest and collaborative way is to feed Wikidata: these are [the basic @thadguidry  rules](https://github.com/schemaorg/schemaorg/issues/280#issuecomment-226664317) to accomplish the task at Wikidata editions,

* Schema.org *Types* mapped using [*Equivalent Class* (P1709)](https://www.wikidata.org/wiki/Property:P1709);
* Schema.org *Properties* mapped using [*Equivalent Property* (P1628)](https://www.wikidata.org/wiki/Property:P1628);
* When there's no equivalent but there is a superproperty available, then it will be mapped using [External Superproperty (P2235)](https://www.wikidata.org/wiki/Property:P2235).

-----

Now, to get back the information, we need  ["figure out the SPARQL for query.wikidata.org that would extract these mappings"](https://github.com/schemaorg/schemaorg/issues/280#issuecomment-226857863), as @danbri  suggested.

## Test results at query.wikidata.org

### Simplest
The "wanted universe" is  provided by  a simple query, and perhaps works fine for a local Wikidata user (at the [query.wikidata.org](https://query.wikidata.org)'s server without *timeout* restrictions), is like
```sparql
SELECT * WHERE {
  ?x ?eqv ?s . 
  FILTER (?eqv = wdt:P1709 || ?eqv = wdt:P1628 || ?eqv = wdt:P2235) .
  FILTER (?s = schema:Person)
}
```
Instead `FILTER (?s = schema:Person)`, need a  kind of  prefixed wildcard (imagine `schema:*`)... Using  regex, for example `FILTER( REGEX(STR(?s), "schema.org") )`, it  produces an  error,  *"Query deadline is expired"*, even when using `LIMIT 1`  clause.

### First working 
working around... This query works!

```sparql
SELECT * WHERE {
{?property wdt:P2235 ?extsuper.}
UNION { ?property wdt:P2236 ?extsub. }
UNION { ?property wdt:P1628 ?extequiv. }
UNION { ?property wdt:P1709 ?_equivalent_class. }
FILTER( REGEX(STR(?extequiv), "schema.org") ||
  REGEX(STR(?extsub), "schema.org") ||
  REGEX(STR(?extsuper), "schema.org") ||
  REGEX(STR(?_equivalent_class), "schema.org")
)
}
```
### filtering only entities

```sparql
SELECT * WHERE {  
       {?x wdt:P2235 ?s.}
       UNION { ?x wdt:P2236 ?s. }
       UNION { ?x wdt:P1628 ?s. }
       UNION { ?x wdt:P1709 ?s. }
       FILTER( REGEX(STR(?s), "schema.org") )
       . FILTER( REGEX(STR(?x), "Q") )  
}
```
