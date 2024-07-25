### Developers

#### Accessing Sources

The Corosync Cluster Engine utilizes git to manage the source tree.

We store our repository on github https://github.com/corosync/corosync.

To obtain a copy of the repository for submitting patches, use git to clone the tree:

    [sdake@cast sdake]$ git clone git://github.com/corosync/corosync.git

For developers with write access, to obtain a writeable copy of the repository, use subversion to checkout the source tree:

    [sdake@cast sdake]$ git clone git@github.com:corosync/corosync.git
 

NOTE Please read the [submitting patches](Submitting-patches) document which describes the best way to submit patches to the project.

#### Defects

If a defect is found in corosync, please discuss it on the [Cluster Labs Users mailing list](https://clusterlabs.org/mailman/listinfo/users). Once the mailing list has determined it is indeed a bug, submit a bug report via [GitHUB issues tracking system](https://github.com/corosync/corosync/issues).

#### Guides
* [A quick introduction to joining the Corosync developer community](A quick introduction to joining the developer community)
* [Code style guidelines](Code-Style-Guidelines)

#### Credits

The credits of the project are maintained in the [AUTHORS](https://github.com/corosync/corosync/blob/master/AUTHORS) file.

#### Bindings
Corosync is C only API, but there exists bindings for other languages.
* [Corosync/CPG implementation of jGCS - Group Communication Service](https://github.com/jopereira/jgcs/tree/master/jgcs-corosync) - Java using JNI
* [ocaml-corosync](https://ocaml.org/p/corosync/latest) - OCaml binding to Corosync

#### Design
* [[Quorum device|https://github.com/corosync/corosync-qdevice/wiki/Design]]

#### Reference documentation
* [The Totem Single-Ring Ordering and Membership Protocol](https://corosync.github.io/corosync/doc/tocssrp95.ps.gz) ([PDF](https://corosync.github.io/corosync/doc/tocssrp95.pdf))- Y. Amir , L. E. Moser , P. M. Melliar-Smith , D. A. Agarwal , P. Ciarfella - 1995
* [The Totem Multiple-Ring Ordering and Topology Maintenance Protocol](https://corosync.github.io/corosync/doc/ACM-TOCS98-Totem.pdf) - D. A. Agarwal , L.E. Moser , P.M. Melliar-Smith , R. K. Budhia - 1998
* [Extended Virtual Synchrony](https://corosync.github.io/corosync/doc/dcs94.ps.gz) ([PDF](https://corosync.github.io/corosync/doc/dcs94.pdf)) - Moser Amir , L. E. Moser , Y. Amir , P. M. Melliar-smith , D. A. Agarwal - 1994
* [Totem: A Reliable Ordered Delivery Protocol for Interconnected Local-Area Networks](https://corosync.github.io/corosync/doc/DAAgarwal.thesis.ps.gz) ([PDF](https://corosync.github.io/corosync/doc/DAAgarwal.thesis.pdf)) - Deborah A. Agarwal - 1994
* [The Totem Redundant Ring Protocol](https://corosync.github.io/corosync/doc/icdcs02.ps.gz) ([PDF](https://corosync.github.io/corosync/doc/icdcs02.pdf)) - R. R. Koch, L. E. Moser, P. M. Melliar-Smith  - 2002
* [Replication Using Group Communication Over a Partitioned Network](https://corosync.github.io/corosync/doc/Yair_phd.ps.gz) ([PDF](https://corosync.github.io/corosync/doc/Yair_phd.pdf)) - Y. Amir - 1995
