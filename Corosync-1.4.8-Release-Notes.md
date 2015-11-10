I am pleased to announce the latest maintenance release of Corosync
1.4.8 available immediately from our website at
http://www.corosync.org/download.

This release is mainly about fixing known bugs.

Complete changelog for 1.4.8:

    Christine Caulfield (5):
          config: Fix 'then' for 'than' typos in messages and some comments.
          totemconfig: Make sure join timeout is less than consensus
          ipcc: Fix ERR_LIBRARY error if finalise called inside dispatch
          totemip: Be more selective when matching bindnetaddr to IP addresses
          totem: Log a message if JOIN or LEAVE message is ignored
    
    Jan Friesse (9):
          Adjust MTU for IPv6 correctly
          config: Make sure user doesn't mix IPv6 and IPv4
          config: Process broadcast option consistently
          config: Ensure mcast address/port differs for rrp
          totem: Inform RRP about membership changes
          totemnet: Add totemnet_member_set_active
          totemrrp: Implement *_membership_changed
          totemudpu: Implement member_set_active
          totemudpu: Send msgs to all members occasionally
    
    Jason (2):
          Reset timer_problem_decrementer on fault
          totem: Ignore duplicated commit tokens in recovery
    
    Lidong Zhong (1):
          objdb: Fix incorrect using lock

Upgrade is highly recommended for users of Flatiron branch.

Thanks/congratulations to all people that contributed to achieve this
great milestone.
