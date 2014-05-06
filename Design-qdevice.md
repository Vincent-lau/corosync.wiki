## Vocabulary
* Qdevice = Daemon running on every node. This one connects to votequorum API. Provides heartbeat to votequorum. Itself does nothing, needs plugin.
* Qnetd = QDevice Network Daemon runs only on one node (at the beginning, make it clusterable in future). It is able to provide arbiter function for multiple clusters.
* Heuristic = "Script" running on every node. If it fails for some amount of runs, quorum is lost.

## Objectives (General)
* ONLY ONE PARTITION ACTIVE AT THE TIME. Partition don't need to be optimal as long as there is ONLY ONE active.
* Plugin based model
  * Plugin for network based quorum (qnetp)
  * Plugin for disk based quorum (qdiskp?)
* Plugin can exchange info between nodes
* Heuristic is stateless
* Bi-directional data-flow (plugin exchanges information with qdevice and vice-verse).

## Objectives (Qnet)
* It's able to run off-site
* If majority of nodes are online, they get quorum even if Qnetd is down
* Ability to arbiter multiple clusters

## Design of Qdevice
* Only one active plugin at a time
* Qdevice is not allowed to kill local corosync

## Design of Qnetd
* Messages are ether in text or TLV format
* Certificate is used for authentication of Qnetp


## Design problems
* To have or not to have Heuristics. If so, we agreed to not allow user defined scripts but rather have well defined hardcoded ones.
* 