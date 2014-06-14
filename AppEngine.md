The site is implemented using Google AppEngine - see appengine.google.com for details.

You can test locally, but sometimes it can be useful to debug with the console in the admin server. By default this is at [ http://localhost:8000/console]( http://localhost:8000/console)

For example, here we import our Python libraries and call the site's API directly:

    import os
    import pprint
    from google.appengine.api import memcache
    from google.appengine.api import mail
    from google.appengine.api import urlfetch
    from google.appengine.ext import db
    #pprint.pprint(os.environ.copy())
    from headers import *
    from api import *
    from parsers import *
    pprint.pprint( "Found %s types." % len( getAllTypes() ) )

