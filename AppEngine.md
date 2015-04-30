The site is implemented using Google AppEngine - see appengine.google.com for details.

You can test locally, but sometimes it can be useful to debug with the console in the admin server. By default this is at [ http://localhost:8000/console]( http://localhost:8000/console)

    import pprint
    from api import *

    pprint.pprint( "Found %s types." % len( GetAllTypes() ) )

    for t in ["Article", "CreativeWork", "Product", "MedicalEntity"]: 
        someType = Unit.GetUnit(t)
        p_subtypes = GetImmediateSubtypes(someType)
        msg =  ( "Direct subtypes of %s: %s" % ( someType.id, 
                                                 ', '.join([str(x.id) for x in p_subtypes]) ) )
        logging.debug(msg) # on cmdline if run as: dev_appserver.py --log_level debug .
        pprint.pprint(msg)

Another example, finding paths from subtypes to supertypes:

    for path in GetParentList( Unit.GetUnit("Restaurant") ):
        pprint.pprint( ', '.join([str(x.id) for x in path ]))

    >>> 'Restaurant, FoodEstablishment, LocalBusiness, Organization, Thing'
    >>> 'Restaurant, FoodEstablishment, LocalBusiness, Place, Thing'


Or 
    pprint.pprint(len(GetParentList(Unit.GetUnit("Volcano"))[0]))

    >>>> 4


    fields = GetSources( Unit.GetUnit("domainIncludes"), Unit.GetUnit("LocalBusiness") )
    for f in fields:
        pprint.pprint(f.id)

    >>>> 'openingHours'
    >>>> 'currenciesAccepted'
    >>>> 'priceRange'
    >>>> 'branchOf'
    >>>> 'paymentAccepted'

For the rest of the Python API, see api.py and accompanying tests/


Here is an example that looks at the outgoing properties attached to each DataType, with particular concern for the different ways of expressing types (these should canonicalize internally to http://schema.org/typeOf btw).

    import pprint
    from api import *

    for t in ["Text", "Date", "Number", "Boolean", "Time", "DateTime"]: 

        pprint.pprint(t)

        myDT = Unit.GetUnit(t)

        for tt in GetTargets(Unit.GetUnit("rdf:type"), myDT):
          msg = "Datatype '%s' has rdf:type: '%s' " % ( myDT.id, tt.id )
          pprint.pprint(msg)

        for tt in GetTargets(Unit.GetUnit("typeOf"), myDT):
          msg = "Datatype '%s' has typeOf: '%s' " % ( myDT.id, tt.id )
          pprint.pprint(msg)

        for a in GetArcsOut(myDT):
          msg = "Datatype '%s' has arc out: '%s' " % (myDT.id, a.id )
          pprint.pprint(msg)
