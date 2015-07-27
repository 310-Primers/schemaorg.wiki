Sometimes the best way to query schema.org's dataset is via commandline tools. This is a place to share ugly hacks:

## N-Triples

N-Triples is a simple W3C format for representing RDF graphs, such as schema.org's data/schema.rdfa

Here is a Python rdflib wrapper to use e.g. as bin/rdfa:

    #!/usr/bin/env python
    import sys
    from rdflib import Graph
    if __name__ == '__main__':
            g = Graph()
            p = Graph()
            u = str(sys.argv[1])
            print "URL: ",u
            g.parse(u, format='rdfa', pgraph=p)#, charset="utf8")
            print "# errors: "
    #        print p.serialize(format="nt")
            print "# data: "
            print g.serialize(format="nt", encoding="utf-8")

(it can report syntax errors if you uncomment the line)

## Awk and sed scripts against ntriples

* rdfa ../../schema.rdfa | grep domainIncludes | grep Vehicle | awk '{print $1}' | sed 's#http://schema.org/##' | sed 's/[<>]//g'

## SPARQL

Sometimes a real query language is useful.

Links:

* Dydra e.g. http://dydra.com/danbri/schema-org
* tests/test_graphs.py - our unit tests can be written in SPARQL