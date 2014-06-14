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
