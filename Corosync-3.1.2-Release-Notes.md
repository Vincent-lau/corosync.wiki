I am pleased to announce the latest maintenance release of Corosync
3.1.2 available immediately from GitHub release section at https://github.com/corosync/corosync/releases or our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains only one (but very important) bug fix, which fixes problem with initialization of knet compression. Bug is present since Corosync 3.1.0 (3.0.X are not affected) and cause overwriting of memory when knet compression is enabled (knet_compression_model is set to value other than none) what (usually) makes corosync crash on start.

Complete changelog for 3.1.2:

    Fabio M. Di Nitto (1):
          knet: pass correct handle to knet_handle_compress

Upgrade is highly recommended.

Thanks/congratulations to all people that contributed to achieve this
great milestone.