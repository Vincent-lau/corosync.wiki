I am pleased to announce the latest maintenance release of Corosync
3.0.3 available immediately from GitHub release section at https://github.com/corosync/corosync/releases or our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains important bug fixes. Most notable ones:

- As previously announced (https://lists.clusterlabs.org/pipermail/developers/2019-June/002198.html) this version contains change in cpg service - only 1 CPG join list confchg event with all joined members is sent by node/group. We haven't received any negative feedback about this change, so that's why it is included.

- Node and ring IDs should be logged consistently

- Fixed serious bug which may result in corrupted packet during recovery phase


Complete changelog for 3.0.3:

    Christine Caulfield (1):
          icmap: fix the icmap_get_*_r functions
    
    Fabian Grünbichler (2):
          cpg: notify_lib_joinlist: drop conn parameter
          cpg: send single confchg event per group on joinlist
    
    Fabio M. Di Nitto (2):
          build: add option for enabling sanitizer builds
          pkgconfig: Add libqb dependency
    
    Jan Friesse (17):
          cpg: Add more comments to notify_lib_joinlist
          cpg: Move filling of member_list to subfunction
          totemsrp: Fix warnings produced by gcc 9.1
          totemconfig: Fix compiler warning
          totemknet: Disable forwarding on shutdown
          vqsim: Fix gitignore
          logging: Add CS_PRI_NODE_ID and CS_PRI_RING_ID
          cfgtool: Remove unused code
          notifyd: Fix warning produced by 32-bit compiler
          init: Use cpgtool instead of cfgtool
          totem: Increase ring_id seq after load
          notifyd: Don't dereference NULL key_name
          man: Fix link_mode priority description
          totemknet: Add locking for log call
          totempg: Check sanity (length) of received message
          totemsrp: Reduce MTU to left room second mcast
          Initialize stack allocated memory
    
    Thomas Lamprecht (3):
          totem: fix check if all nodes have name attrs in multi-link setups
          totem: fix check if all nodes have same number of links
          man: Fix corosync.conf knet pong count default
    
    dkutergin (1):
          corosync-notifyd: Add option to disable DNS lookup

Upgrade is highly recommended.

Thanks/congratulations to all people that contributed to achieve this
great milestone.