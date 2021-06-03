I am pleased to announce the latest maintenance release of Corosync
3.1.4 available immediately from GitHub release section at https://github.com/corosync/corosync/releases or our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains important bugfix in cmap stats map where iterate operation may result in corosync crash.

Complete changelog for 3.1.4:

    Christine Caulfield (1):
          stats: fix crash when iterating over deleted keys
    
    Jan Friesse (1):
          man: Add note about single node configuration

Upgrade is highly recommended.

Thanks/congratulations to all people that contributed to achieve this great milestone.