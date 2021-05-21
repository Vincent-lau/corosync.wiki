I am pleased to announce the latest maintenance release of Corosync
3.1.3 available immediately from GitHub release section at https://github.com/corosync/corosync/releases or our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains mostly smaller bugfixes and one smaller feature. It's now possible to run `corosync -v` to get list of supported crypto and compression models which can be used in `corosync.conf`.

Complete changelog for 3.1.3:

    Ferenc Wágner (1):
          man: corosync-cfgtool.8: use proper single quotes

    Jan Friesse (8):
          config: Properly check crypto and compress models
          totemconfig: Ensure strncpy is always terminated
          main: Mark crypto_model key read only
          main: Add support for cgroup v2
          cfg: corosync_cfg_trackstop blocks forever
          man: Add info about cgroup v2 behavior
          Revert "man: Add info about cgroup v2 behavior"
          Revert "main: Add support for cgroup v2"

Upgrade is highly recommended.

Thanks/congratulations to all people that contributed to achieve this great milestone.