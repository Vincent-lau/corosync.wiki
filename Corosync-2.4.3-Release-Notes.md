I am pleased to announce the latest maintenance release of Corosync
2.4.3 available immediately from our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains a lot of fixes. New feature is support for heuristics in qdevice.

Complete changelog for 2.4.3:

    Adrian Vondendriesch (1):
          doc: document watchdog_device parameter
    
    Andrew Price (1):
          Main: Call mlockall after fork
    
    Bin Liu (7):
          Totempg: remove duplicate memcpy in mcast_msg func
          Qdevice: fix spell errors in qdevice
          logconfig: Do not overwrite logger_subsys priority
          totemconfig: Prefer nodelist over bindnetaddr
          cpghum: Fix printf of size_t variable
          Qnetd lms: Use UTILS_PRI_RING_ID printf format str
          wd: Report error when close of wd fails
    
    Christine Caulfield (6):
          votequorum: Don't update expected_votes display if value is too high
          votequorum: simplify reconfigure message handling
          quorumtool: Add option to show all node addresses
          main: Don't ask libqb to handle segv, it doesn't work
          man: Document -a option to corosync-quorumtool
          main: use syslog & printf directly for early log messages
    
    Edwin Torok (1):
          votequorum: make atb consistent on nodelist reload
    
    Ferenc Wágner (7):
          Fix typo: Destorying -> Destroying
          init: Add doc URIs to the systemd service files
          wd: fix typo
          corosync.conf.5: Fix watchdog documentation
          corosync.conf.5: add warning about slow watchdogs
          wd: remove extra capitalization typo
          corosync.conf.5: watchdog support is conditional
    
    Hideo Yamauchi (1):
          notifyd: Add the community name to an SNMP trap
    
    Jan Friesse (11):
          Logsys: Change logsys syslog_priority priority
          totemrrp: Fix situation when all rings are faulty
          main: Display reason why cluster cannot be formed
          totem: Propagate totem initialization failure
          totemcrypto: Refactor symmetric key importing
          totemcrypto: Use different method to import key
          main: Add option to set priority
          main: Add support for libcgroup
          totemcrypto: Fix compiler warning
          cmap: Remove noop highest config version check
          qdevice: Add support for heuristics
    
    Jan Pokorný (2):
          Spec: drop unneeded dependency
          Spec: make internal dependencies arch-qualified
    
    Jonathan Davies (1):
          cmap: don't shutdown highest config_version node
    
    Kazunori INOUE (1):
          totemudp: Remove memb_join discarding
    
    Keisuke MORI (1):
          Spec: fix arch-qualified dependencies
    
    Khem Raj (1):
          Include fcntl.h for F_* and O_* defines
    
    Masse Nicolas (1):
          totemudp: Retry if bind fails
    
    Richard B Winters (1):
          Remove deprecated doxygen flags
    
    Takeshi MIZUTA (3):
          man: Fix typos in man page
          man: Modify man-page according to command usage
          Remove redundant header file inclusion
    
    yuusuke (1):
          upstart: Add softdog module loading example


Upgrade is (as usually) highly recommended.

Thanks/congratulations to all people that contributed to achieve this
great milestone.
