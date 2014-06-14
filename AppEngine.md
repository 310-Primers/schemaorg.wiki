The site is implemented using Google AppEngine - see appengine.google.com for details.

You can test locally, but sometimes it can be useful to debug with the console in the admin server. By default this is at [ http://localhost:8000/console]( http://localhost:8000/console)

For example, here we import our Python libraries and call the site's API directly:

    import pprint
    from api import *

    pprint.pprint( "Found %s types." % len( getAllTypes() ) )

    logging.info("Logging ID of this type to commandline console: %s" % tArticle.id)

    p_subtypes = getImmediateSubtypes(tArticle)
    for t in ["Article", "CreativeWork", "Product", "MedicalEntity"]: 
        someType = Unit.GetUnit(t)
        msg =  ( "Direct subtypes of %s: %s" % ( someType.id, ', '.join([str(x.id) for x in p_subtypes]) ) )
        logging.debug(msg) # see this on commandline if server launched with: dev_appserver.py --log_level debug .
        pprint.pprint(msg)