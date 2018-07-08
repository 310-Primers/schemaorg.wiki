## Some of the properties listed don't seem relevant to my location.  What should I do?


Just omit the property when you don't have data about it or do not need the information.

A community member in North America raised several examples of properties that didn't seem relevant to his location.  One example is [acrissCode](https://auto.schema.org/acrissCode).  ACRISS is used in Europe, Middle East and Africa, and respective data can be valuable in rental car mark-up in those markets.

Another example is [roofLoad](https://auto.schema.org/roofLoad), which may be more important in some markets such as Europe than in others.

It is a principle of schema.org to provide properties that may not be applicable in all contexts, i.e. the existence of this property does not imply they must or should be used. They are simply an option.

## The property name is not what I call it in my country

One of the requirements of schema.org is that the terminology and textual elements should be precise yet understandable for developers from all over the world, the majority being non-native speakers of English.

The naming of properties is a balance between wide application, and wide familiarity.  Some properties can be used with many entity types, and will be more general in their names.  

When there is a notable difference in terminology between British and American English, the definitions in the official documentation may note the terminology of both.  For example, definition of the [Apartment](https://schema.org/Apartment)  entity type, taken from Wikipedia, notes the difference in terminology between British and American English.  

There will always be regional variations in how speakers refer tocertain entities and properties.  Schema.org's focus is to disambiguate terminological differences **that could result in genuine confusion** by users.  

Sometimes, schema.org uses wording in its definitions that introduces a cultural bias, but keep in mind that we always have to strike a balance between maximum familiarity (referring to categories of existence that the target audience comprehends well) and maximum genenericness. If we call a class "LocationOfSalesOfServiceProvisioning", we make clear that we want not only shops but also bus stops and canoe rental places. If we use "shop" or "store" or "local business", we make it easy for the many local businesses to find the proper type and harder for the edge cases.

The schema.org community welcomes requests submitted in GitHub to improve the definitions of entities and properties so that they are understandable to audiences in different countries.  The original question prompted a action to revise terminology relating to camping, which differs in British and American English.  

As a general practice, schema.org does not rename properties unless the current naming is found to be causing widespread problems and mis-use.  Becuase current  properties are widely deployed in existing IT systems, it is disruptive to rename these properties, and so this is only done in exceptional circumstances.


## It doesn't seem that an entity type or property is available that I need 

First, look over the definitions of entity types and properties. They will often provide examples to indicate their range of uses. The definition is sometimes broader than the name of the property might first imply. 

Also, check that the property you want is not associated with a parent entity type, or another entity type. For example, Cars have many properties.  Many of these properties at the level of Vehicle, since they apply to motorbikes, coaches, and maybe boats and airplanes alike.

If a property for an entity type is missing that you need, you are welcome to propose the new property by raising an issue in GitHub.
