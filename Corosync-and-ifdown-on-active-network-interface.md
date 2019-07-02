### How does ifdown of an active interface work?

With Corosync 3 and knet transport nothing bad happens.

Before Corosync 3 the behavior was very poor. Corosync was monitoring interfaces it was using looking for an event indicating the interface has been taken out of service. When that happened, it rebound to the localhost IP address. The reason it was doing this was some individuals want to use Corosync locally with only 1 node, and then when a network interface becomes available, form a proper cluster. This requirement is really no longer valid and it is not supported by Corosync 3.

So with Corosync 3 it is possible to simulate network failure by using ifdown. This method is not recommended because it tests different code path. Best way (and only one when Corosync < 3 is used) to simulate split brain is to use iptables to block the incoming and outgoing udp traffic on the corosync port.