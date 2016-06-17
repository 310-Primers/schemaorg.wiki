The issue 280 started with the title's suggestion, *"Schema.org should have mappings to Wikidata terms where possible"*, but the simplest and collaborative way is to feed Wikidata: these are [the basic @thadguidry  rules](https://github.com/schemaorg/schemaorg/issues/280#issuecomment-226664317) to accomplish the task at Wikidata editions,

* Schema.org *Types* mapped using [*Equivalent Class* (P1709)](https://www.wikidata.org/wiki/Property:P1709);
* Schema.org *Properties* mapped using [*Equivalent Property* (P1628)](https://www.wikidata.org/wiki/Property:P1628);
* When there's no equivalent but there is a superproperty available, then it will be mapped using [External Superproperty (P2235)](https://www.wikidata.org/wiki/Property:P2235).

-----

Now, to get back the information, we need  ["figure out the SPARQL for query.wikidata.org that would extract these mappings"](https://github.com/schemaorg/schemaorg/issues/280#issuecomment-226857863), as @danbri  suggested.

## Test results at query.wikidata.org

... plese show your tests here!!

  


