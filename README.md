# Meresco Components

Components to build search engines, repositories and archives with
[Meresco](https://github.com/seecr/meresco-core): an HTTP server and handlers, SRU
search, CQL query rewriting, drilldown, XML and JSON conversion, logging, sessions,
autocomplete and more.

Meresco Components is maintained and in production every day: Edurep (Kennisnet) runs
on it, and HBO Kennisbank (SURF) runs on Meresco. It is developed by [Seecr](https://seecr.nl) since 2007,
with SURF, Kennisnet, Beeld en Geluid and others.

## How it works

Every component is an observable. A Meresco application is a tree of components, its
DNA: a component handles a message and passes messages on to the components below it.
An HTTP server that answers SRU requests:

```python
from meresco.core import Observable
from meresco.components.http import ObservableHttpServer, BasicHttpHandler, PathFilter
from meresco.components.sru import SruParser, SruHandler
from weightless.core import be

def dna(reactor, port):
    return (Observable(),
        (ObservableHttpServer(reactor, port=port),
            (BasicHttpHandler(),
                (PathFilter("/sru"),
                    (SruParser(),
                        (SruHandler(),
                            (index,),          # answers executeQuery and retrieveData,
                        )                      # for example with meresco-lucene
                    )
                )
            )
        )
    )

server = be(dna(reactor, 8000))
```

The main packages:

- `meresco.components.http`: the HTTP server, request filters, static files, sessions,
  basic authentication, IP filters, running behind a proxy.
- `meresco.components.sru`: SRU and SRW search, and an SRU update client.
- `meresco.components.cql`, `drilldown`, `autocomplete`, `suggestion`: queries, facets
  and suggestions.
- `meresco.components.log`: query and request logs.
- Converters between XML, fields and JSON, XSLT crosswalks, periodic downloads and
  timed caches.

## The Meresco repositories

- [meresco-core](https://github.com/seecr/meresco-core): observables and message
  passing; the base of all the others.
- [weightless-core](https://github.com/seecr/weightless-core): the coroutine-based I/O
  Meresco runs on.
- **meresco-components**: this repository.
- [meresco-oai](https://github.com/seecr/meresco-oai): the components to build an
  OAI-PMH repository.
- [meresco-lucene](https://github.com/seecr/meresco-lucene): Lucene search, through
  PyLucene.
- [meresco-xml](https://github.com/seecr/meresco-xml),
  [cqlparser](https://github.com/seecr/cqlparser): XML handling and the CQL parser.
- [metastreams-harvester](https://github.com/seecr/metastreams-harvester): the harvester.

## Installing

The easiest way is with Seecr's Debian packages (`python3-meresco-components` and its
dependencies), available by subscription. [Get in touch](https://seecr.nl/en/contact).

From source: the dependencies are in `deps.txt`. Run the tests with:

```sh
cd test
./alltests.sh
```

## License

GPL-2.0, see [COPYING](COPYING).
