### Release Policy

The OpenAIS Standards Based Cluster Framework releases software periodically when new features are introduced or bugs are fixed.

When releasing software for a stable branch such as Whitetank or Picacho, a full [LCOV](http://ltp.sourceforge.net/coverage) code coverage report and [SAF-Test](http://saftest.sourceforge.net/) test runs are required.

When releasing development releases or trunk, these reports are not required. Occasionally they will be published, especially when new services are introduced and their conformance to the [The Application Interface Specification](http://www.saforum.org/Service-Availability-Forum:-Application-Interface-Specification~217404~16627.htm) are being improved.

Our project has a general goal of 80% code coverage, however, currently because of bugs in the LCOV tool relating to threads, it is not possible to retrieve this output from the thread related services such as the Availability Management Framework (AMF).
