
I am pleased to announce the latest maintenance release of Corosync
3.0.1 available immediately from our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains important fix for hostname resolving which should now work much better.

Complete changelog for 3.0.1:

    Fabio M. Di Nitto (1):
          [totemknet] update for libknet.so.2.0.0 init API
    
    Ferenc Wágner (3):
          More natural error messages
          Don't declare success early
          Config version must be specified
    
    Jan Friesse (1):
          totemip: Use AF_UNSPEC for ipv4-6 and ipv6-4
    
    Jan Pokorný (1):
          init: Enable StopWhenUnneeded


Upgrade is highly recommended.

Thanks/congratulations to all people that contributed to achieve this
great milestone.
