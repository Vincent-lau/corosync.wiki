I am pleased to announce the latest maintenance release of Corosync
3.1.7 available immediately from the GitHub release section at https://github.com/corosync/corosync/releases or our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains important bugfixes and the knet_mtu (for more information please see corosync.conf(5)) feature.

Complete changelog for 3.1.7:

    Andreas Grueninger (1):
          totemconfig: Check uname return value correctly

    Christine Caulfield (1):
          log: Configure knet logging to the same as corosync

    Ferenc Wágner (1):
          Remove bashism from configure script

    Jan Friesse (6):
          totemudpu: Don't block local socketpair
          pkgconfig: Export corosysconfdir
          totempg: Fix alignment handling
          logrotate: Use copytruncate method by default
          configure: Modernize configure.ac a bit
          totemconfig: Add support for knet_mtu

Upgrade is highly recommended. 

Thanks/congratulations to all people that contributed to achieve this great milestone.
