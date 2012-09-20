## General
* [Why was Corosync created?](why-was-corosync-created)
* What license is Corosync released under?
* What OS and architectures are supported?
* What Linux distributions include Corosync?
* Why doesn't this project release binaries?
* What features does this project provide?

### Installation, Configuration, and Troubleshooting

* How do I install corosync?
* How do I configure the base protocol?
* How do I configure the logging system?
* How do I configure the firewall?
* How do I run the example programs?
* How do I configure Corosync to work with modern Cisco Switch hardware?
* How does ifdown of an active network interface work?
* How do I report a segfault to the mailing list?

### Development Questions

* How do I debug into the libraries?



### Why was Corosync created?

Corosync was created from a derivative work of the openais project.

For 6 years, the openais project operated to implement Service Availability Forum APIs. After 6 years of development of a few APIs, we found ourselves consumed by the challenging task of creating the infrastructure on which the APIs would run. The infrastructure, such as interprocess communication, network protocols, recovery synchronization, timers, logging and tracing, and other components turned out to be more challenging then implementing any APIs on top.

The Corosync Cluster Engine project was created to recognize the reality that the cluster infrastructure was deserving of its own project and unique community. We placed high priority on creating a resilient and compact design that met all of the gaps we had identified through our experiences working with openais, and later Pacemaker and Apache Qpid. In the process, we made a serious and successful attempt at unifying the various cluster infrastructure communities and users into one code base. We reused ~80% of the code from openais in the Corosync implementation. The remaining 20% was mostly focused around the actual APIs which are out of scope for Corosync's mission.

Other projects such as the OCFS2 and GFS filesystem integration layer, CLVM, Pacemaker and Apache Qpid further expand Corosync's field deployments, and directly improve its quality through a large deployment community.

What software versions provide which features:

| Project|	branch|	version|	infrastructure|
---|---|---|---
|OpenAIS|	whitetank|	0.80.6|	YES|
|OpenAIS|	wilson|	1.x|	NO|
|Corosync|	flatiron|	1.x|	YES|
|Corosync|	needle|	2.x|	YES|

As can be seen from the above table, OpenAIS whitetank was essentially split into two projects. Infrastructure went to Corosync while SA Forum APIs went to OpenAIS wilson. With Corosync 2.x, we decided to focus on small, well tested set of core services and stopped development of OpenAIS completely.
