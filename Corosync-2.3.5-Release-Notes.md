I am pleased to announce the latest maintenance release of Corosync
2.3.5 available immediately from our website at
http://www.corosync.org/download.

This release contains one long time wanted feature and that's removal of 1M limit for cpg messages. Other patches are mostly fixes of known bugs.

Complete changelog for 2.3.5:

    Andrey N. Groshev (1):
          totemsrp: Format member list log as unsigned int
    
    Christine Caulfield (9):
          manpage: Fix English
          Votequorum: Fix auto_tie_breaker default
          Don't allow both two_node and auto_tie_breaker in corosync.conf
          cpg: Add support for messages larger than 1Mb
          quorum: don't allow quorum_trackstart to be called twice
          totemconfig: Check for duplicate nodeids
          totem: Log a message if JOIN or LEAVE message is ignored
          totemsrp: Improve logging of left/down nodes
          votequorum: Fix auto_tie_breaker behaviour in odd-sized clusters
    
    Fabio M. Di Nitto (1):
          [crypto] fix crypto block rounding/padding calculation
    
    Jan Friesse (16):
          Adjust MTU for IPv6 correctly
          init: Don't wait for ipc if corosync doesn't start
          Store configuration values used by totem to cmap
          man page: Improve description of token timeout
          config: Make sure user doesn't mix IPv6 and IPv4
          config: Process broadcast option consistently
          config: Ensure mcast address/port differs for rrp
          automake: Check minimum automake version
          Set RR priority by default
          Log auto-recovery of ring only once
          corosync_ring_id_store: Use safer permissions
          Handle adding and removing UDPU members atomically
          Really add cpghum
          Add note about rrp active beeing unsupported
          Log: Add logrotate configuration file
          Don't link with libz when not needed
    
    Jason (2):
          Reset timer_problem_decrementer on fault
          totem: Ignore duplicated commit tokens in recovery

Not a big release, but upgrade is highly recommended (especially for votequorum users).

Thanks/congratulations to all people that contributed to achieve this
great milestone. 