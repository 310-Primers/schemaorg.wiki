Note: the topic of Multi Typed Entities (MTEs) routinely generates questions.  We will continue to add information to this page as questions arise, or developments happen.

##  What are MTEs?

An MTE is used when a single entity is defined by more than one type.  That is, the data publisher can indicate two or more entity types to describe the entity.

## How do MTEs differ from multiple inheritence?

The [data model](https://schema.org/docs/datamodel.html) of schema.org supports a multiple inheritance hierarchy where each type may be a sub-class of multiple types.

For example, the LocalBusiness entity type belongs to both the Place and  Organization entity types.  It inherits properties from both.

MTEs extend the concept of multiple inheritence by allowing data publishers to specify more than one entity type.

## When should you use MTEs?

*Case 1: When there is an overlap in the types of entities involved*

Example: A Book can also be a Product.  Not every Book has an offer associated with it.  But a Book that has an offer would be a Product as well.  When the publisher needs to use properties associated with another schema.org entity type, they can use the MTE.  

*Case 2: When you want to indicate more specialized types*

Example: An Asiatic lion is a Thing, but also an animal.  However, schema.org doesn't have a distinct entity type for animals.  To indicate that an Asiatic lion is a type of animal, it is necessary to use another vocabulary, such as Wikidata.  The online publisher can indicate that the entity is Thing in schema.org  with a property of `"name": "Asiatic lion"`, and also indicate it is an type of animal or a [type of lion](https://www.wikidata.org/wiki/Q140) using Wikidata or some other vocabulary.


## How does one specify MTEs?

In many cases, specifying MTEs is straightforward.  Instead of listing just one entity type, the data publisher lists two or more.  The can then use properties from any of the properties listed.  The schema.org official documentation provides an extensive example of MTEs for [Hotels](https://schema.org/docs/hotels.html).

How MTEs are specified varies according to the syntax used.

In JSON-LD, create an array and list the Types in the array:

```
"@context": "http://schema.org/",
"@type": ["HotelRoom","Product"],
```


For example, to indicate in JSON-LD that a Product is sushi using Wikidata:

    { 
    "@context":"http://schema.org", 
    "@type":["Product", "https://www.wikidata.org/wiki/Q192935, "https://www.wikidata.org/wiki/Q46383", 
    "https://www.wikidata.org/wiki/Q44480854"], 
    "url":"https://www.pfchangs.com/menu/main/sushi", 
    "brand":{ 
    "@id":"https://www.pfchangs.com", 
    "@type":"Organization",
    }


In RDFa, include the types in the `typeof` property :

`<div vocab="http://schema.org/" typeof="HotelRoom Product">`


In Microdata, the types are indicated with URLs and can be listed within the `itemtype` property:

`<div itemscope itemtype="http://schema.org/HotelRoom http://schema.org/Product">`

Microdata also provides a special property called `additionalType` to specify additional types.  Its use is optional.


## Are there other ways to indicate MTEs?

Yes, but they can be more complex.  When more than one entity type occurs, they can sometimes cross-reference one another.  Data publishers can use IDs to acccomodate such cross-references.  An example of how to use IDs is provided in an [example of a LocalBusiness](https://www.w3.org/wiki/WebSchemas/MultipleTypesSDO#All_in_one_Linked_Data_solution).

* In microdata, by using the `itemid` property
* In RDFa, by using the `resource` property
* In JSON-LD, by using `"@id"`


## Are there any problems with using MTEs?

Some tools will not validate MTE data properly. MTEs do introduce some parsing complexity that some tools don't yet support.  Microdata support for MTEs is considered non proper.

The use of vocabularies other than scheam.org in MTEs may not be recognized by some tools.

Currently, MTEs expressed in JSON-LD seem to enjoy widest support.

As a general rule, only use a MTE when you need to describe properties of different entity types together.  In some cases, it may be possible to separate statements relating to different entity types.  


## I don't know which entity type is best to use to describe an event, which could be classified more than one way. Should I include all of them?

...(Answer pending)


## The [Hotel](https://schema.org/docs/hotels.html) example uses the Product entity type, not the Offer type.  Why?

...(Answer pending)


