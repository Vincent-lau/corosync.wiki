I am pleased to announce the latest maintenance release of Corosync
1.4.7 available immediately from our website at
http://www.corosync.org/download.

This release is mainly about fixing known bugs.

Complete changelog for 1.4.7:

    Christine Caulfield (2):
          Add timestamps to the Corosync black-box output
          cpg: Avoid list corruption
    
    Dan Clark (1):
          ipcc: Avoid leak of dup'ed client file descriptor
    
    Eric Raymond (2):
          Fix for incorrect troff escapes in logsys_overview
          Fix patch for corosync.conf.5
    
    Evgeny Barskiy (1):
          corosync to start in infiniband + redundant ring active/passive mode
    
    Jan Friesse (18):
          logsys: Handle full /dev/shm correctly
          Make coverity target a little more strict
          totem: Properly free inbuf when NSS fails
          ipcs: Check setsockopt ret value for SO_PASSCRED
          totemip: Check setsockopt return value
          Properly check result of stat func in coroparse
          Ensure exit handler is really signaled
          hdb: unlock hdb database when instance init fails
          confdb: check if find_iter_context returned NULL
          ipcs: Backport socket creds handling from libqb
          ipcs: Set SO_PASSCRED also on listening socket
          cpg: Refactor mh_req_exec_cpg_procleave
          cpg: Make sure nodid is always logged as hex num
          cpg: Make sure left nodes are really removed
          totemiba: Fix incorrect failed log message
          totemiba: Use size of struct mcast in MTU check
          logsys: Log error if blackbox cannot be created
          Move ringid store and load from totem library
    
    Masatake YAMATO (1):
          Free object allocated at quorum_register_callback
    
    Yevheniy Demchenko (5):
          totemiba: Properly allocate RDMA buffers
          totemiba: Del channel fd from poll before destroy
          totemiba: Fix parameters position for poll_add
          totemiba: Check if configured MTU is allowed by HW
          totemiba: Add multicast recovery

Upgrade is highly recommended for users of Flatiron branch.

Thanks/congratulations to all people that contributed to achieve this
great milestone.
