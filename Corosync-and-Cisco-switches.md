Some Cisco switches do not support IP multicast in the default shipped configuration. Before making any changes to your Cisco switches it is adviseable to contact your Cisco TAC to ensure the changes will have no negative consequences in your network.

Timothy Ward reported on the mailing list the following:

"High end Cisco switches do not work with Corosync "out of the box". Corosync uses IP Multicast to communicate between nodes. For example I have a Cisco 6513 with a sup720 (switching/routing engine) which by default is not configured for IP Multicast.

To fix this do the following:

    switch# config t
    switch(config)# ip multicast-routing
    switch(config)# int vlan1
    switch(config-if)# ip pim sparse-dense-mode
    switch(config-if)# ^Z
    switch# wr

* You first have to enable multicast on the switch globally
* You then pick the vlan your nodes are using (replace vlan1 with your vlan)
* Turn on PIM routing for your subnet

[Cisco Technical Paper on using Clustering Software with Modern Cisco Switches](http://www.cisco.com/en/US/products/hw/switches/ps708/products_tech_note09186a008059a9df.shtml)