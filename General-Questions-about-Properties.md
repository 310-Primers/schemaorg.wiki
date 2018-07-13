## Some of the properties listed don't seem relevant to my location.  What should I do?


Just omit the property when you don't have data about it or do not need the information.

A community member in North America raised several examples of properties that didn't seem relevant to his location.  One example is [acrissCode](https://auto.schema.org/acrissCode).  ACRISS is used in Europe, Middle East and Africa, and respective data can be valuable in rental car mark-up in those markets.

Another example is [roofLoad](https://auto.schema.org/roofLoad), which may be more important in some markets such as Europe than in others.

It is a principle of schema.org to provide properties that may not be applicable in all contexts, i.e. the existence of this property does not imply they must or should be used. They are simply an option.

## The property name is not what I call it in my country

One of the requirements of schema.org is that the terminology and textual elements should be precise yet understandable for developers from all over the world, the majority being non-native speakers of English.

The naming of properties is a balance between wide application, and wide familiarity.  Some properties can be used with many entity types, and will be more general in their names.  

When there is a notable difference in terminology between British and American English, the definitions in the official documentation may note the terminology of both.  For example, definition of the [Apartment](https://schema.org/Apartment)  entity type, taken from Wikipedia, notes the difference in terminology between British and American English.  

Schema.org generally strives towards neutral, broadly understandable use of English. We have a separate activity on mapping our terms to those in the Wikidata project, which is the language-neutral database (or "Knowledge Graph") shared by all the language-specific Wikipedias. Contributing via Github to those mappings, so we can make use of the multi-linguage translations held in Wikidata, would be a vastly more useful thing to do than sending shouty emails. For example, https://www.wikidata.org/wiki/Q832778 ('camp site' etc.) is linked to 30 different language wikis, and has translated labels and "also known as" phrases.

In a few cases Schema.org has had to pick a spelling variant and when in that situation we go with the US variant, so we chose "color" over "colour". In other cases when a phrase is involved e.g. https://pending.schema.org/WorkersUnion - we have tried to use something that is clear, avoiding "Trade Union" vs "Labor Union" vs "Labour Union", even if "WorkersUnion" is a somewhat less familiar formulation. Schema.org is a project for the whole Web and not just for the United States of America, and has benefited from contributions and collaborations from all around the world. It is documented in English and frequently updated, which makes complete translations difficult, but it is unambiguously meant for global use. While it's far from perfect, we are not going to reach our full potential here if contributors choose to waste their time arguing in email when they could be building things or collaborating in more practical ways.

There will always be regional variations in how speakers refer to certain entities and properties.  Schema.org's focus is to disambiguate terminological differences **that could result in genuine confusion** by users.  

Sometimes, schema.org uses wording in its definitions that introduces a cultural bias, but keep in mind that we always have to strike a balance between maximum familiarity (referring to categories of existence that the target audience comprehends well) and maximum genenericness. If we call a class "LocationOfSalesOfServiceProvisioning", we make clear that we want not only shops but also bus stops and canoe rental places. If we use "shop" or "store" or "local business", we make it easy for the many local businesses to find the proper type and harder for the edge cases.

The schema.org community welcomes requests submitted in GitHub to improve the definitions of entities and properties so that they are understandable to audiences in different countries.  The original question prompted an action to revise definitions relating to camping, which differs in British and American English.  

As a general practice, schema.org does not rename properties unless the current naming is found to be causing widespread problems and mis-use.  Becuase current  properties are widely deployed in existing IT systems, it is disruptive to rename these properties, and so this is only done in exceptional circumstances.



