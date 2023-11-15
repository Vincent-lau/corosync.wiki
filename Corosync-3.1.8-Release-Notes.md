I am pleased to announce the latest maintenance release of Corosync
3.1.8 is available immediately from the GitHub release section at https://github.com/corosync/corosync/releases or our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains mostly smaller bugfixes and improvements of Rust bindings.

Complete changelog for 3.1.8:

    Christine Caulfield (10):
          bindings: Add Rust bindings
          rust: Make it work on FreeBSD
          Rust: 'fix' clippys for Rust 1.67
          knet: use knet TRACE logging level if available
          Rust: Remove obsolete bindgen flag
          parser: Allow a non-breaking space as 'whitespace'
          rust: Remove some pointless casts
          config: Fail to start if ping timers are invalid
          man: Update the corosync_overview manpage
          rust: Improve vector initialisation
    
    Jan Friesse (3):
          rust: Remove tests from check scripts
          build: Fix rust make -j build dep for distcheck
          spec: Migrate to SPDX license
    
    Machiry Aravind Kumar (1):
          Handling integer overflow issues

Upgrade is highly recommended.

Thanks/congratulations to all people that contributed to achieve this great milestone. 
