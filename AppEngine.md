The site is implemented using Google AppEngine - see appengine.google.com for details.


## Getting Started running schema.org locally

The Schema.org site is implemented as a small Python application for 
Google AppEngine. You can use it to test ideas for changes to the site (usually
schemas, examples and other documentation; occasionally site functionality). 

To make test versions of the site (on your own machine or for publication on appspot.com) 
you'll need to install a version of the AppEngine SDK. Windows, Linux and OSX versions are
available. Make sure to choose the *Python* version.

AppEngine is documented at https://cloud.google.com/appengine/docs but here are a few points that may help.

### Docker

If you have [Docker](https://www.docker.com/), you can get started in no time using the [mgood/appengine-python](https://hub.docker.com/r/mgood/appengine-python/) image.

For example, this one-liner would start the Web server on port 8080:

```bash
docker run --rm -it --name appengine --expose 8080 -p 8080:8080 -v `pwd`:/workspace mgood/appengine-python dev_appserver.py --use_mtime_file_watcher --host=0.0.0.0 /workspace
```

Note: if you're on OSX, you can find the IP of the machine with `docker-machine ip default` (assuming that `default` is the name of the virtual machine).

### Installation

Go to https://cloud.google.com/appengine/downloads and select "Google AppEngine SDK for Python", e.g. for Windows,
GoogleAppEngine-1.9.20.msi looks likely the best option. Pick it from the table and install as usual locally.




### Windows-specific notes

Note that if you are on Windows you will also need to follow instructions for installing an appropriate version of Python; it is bundled for OSX.

The notes in that page then say,

"To install the SDK on Windows: Double-click the SDK file you
downloaded (GoogleAppEngine-1.9.20.msi) and follow the prompts to
install the SDK. You will need Python 2.7 to use the App Engine SDK,
because the Development Server is a Python application. Download
Python 2.7.X (don't use a higher version) from the Python web site."

So if you don't have Python already, your next stop then will be
https://www.python.org/download/releases/2.7.4/  and there are a few
relevant Windows links there:

Windows x86 MSI Installer (2.7.4) (sig)
Windows x86 MSI program database (2.7.4) (sig)
Windows X86-64 MSI Installer (2.7.4) [1] (sig)
Windows X86-64 program database (2.7.4) [1] (sig)
Windows help file (sig)

You'll likely want to install a pair of installer plus perhaps/optionally 'program database' (whatever that is). If you have a non 2.7.x version of Python installed already, then I guess things are more complex and it might make sense to use a VM or a different system user etc to set up an AppEngine-friendly environment. Windows users - please feel free to improve these docs!

## Get a copy of schema.org filetree from Github

Once you have AppEngine and Python working, grab a copy of the schema.org repo via Git and you should be able to run it on localhost
fairly easily. One possible gotcha there is anti-virus / security settings which might prevent you running a local server.

The usual way to do this is by running "git clone https://github.com/schemaorg/schemaorg.git" but if you don't have a Git installation yet, you can find 
.zip downloads at https://github.com/schemaorg/schemaorg/ too.

## Using AppEngine

There are basically two ways of using AppEngine: through the GUI, and on the commandline. The commandline tools (at least in OSX, Linux) are installed via a menu option in the GUI. 

### Commandline usage

From the main top-level directory containing a file called "app.yaml" you can:

* test locally on your machine by running e.g. "dev_appserver.py ." - the site will be served by default at http://localhost:8080/
* push this local version to appspot.com for publication: "appcfg.py update ." 

The app.yaml file begins with a declaration e.g. "application: sdo-ganymede" which names an app/site on appspot.com that this appengine site should be published to. You can set up temporary test sites and change app.yaml to point to them. For simple testing purposes, testing locally (via GUI or dev_appserver.py) is often sufficient.

## Testing software changes in AppEngine

Most contributors to schema.org will only care about changing schemas, examples, docs. A few of us are also involved with the Python code. Here are some notes on testing changes locally and using the schema.org internal API within the browser-based dev console provided by AppEngine.

You can test locally, but sometimes it can be useful to debug with the console in the admin server. By default this is at [ http://localhost:8000/console]( http://localhost:8000/console)

    import pprint
    from api import *

    read_schemas() # previously automatic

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
