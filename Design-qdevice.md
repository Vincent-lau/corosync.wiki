## Vocabulary
* Qdevice = Daemon (not part of corosync process) running on every node. This one connects to votequorum API. Provides heartbeat to votequorum. Itself does nothing, needs plugin.
* Qnetd = QDevice Network Daemon runs only on one node (at the beginning, make it clusterable in future). It is able to provide arbiter function for multiple clusters.
* Heuristic = "Script" running on every node. If it fails for some amount of runs, quorum is lost.
* Votequorum = Main corosync quorum provider and API. QDevice calls Votequorum API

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
* If majority of nodes are online, they get quorum even if Qnetd is down (this may become a problem)
* Ability to arbiter multiple clusters
* Is clusterable (not in first version)

## Design of Qdevice
* Only one active plugin at a time
* Qdevice is not allowed to kill local corosync

## Design of plugins (general)
* To decide what plugin will be:
  1. Plugin is .so with well defined API loaded via dynload
  2. Plugin is simple cli app started by and comunicating via stdin/stdout with qdevice.

## Design of Qnetd
* Messages are ether in text or TLV format
* Certificate is used for authentication of Qnetp

## Design problems
* To have or not to have Heuristics. If so, we agreed to not allow user defined scripts but rather have well defined hardcoded ones. If there will be Heuristics, it must not have scores (known to not work properly in qdisk). Recommended is to not have heuristics at all (more nodes + scoring = problem).
* We will probably need messages exchange between nodes (in qdevice). This needs to work during sync. This means to implement simple form of message sending in votequorum. Such message passing doesn't fulfill some properties (especially total ordering)

## Behavior
* There must be well defined behavior/use-case/failure path
  1. Qnetd without heuristics - tiebreaker. Qnetd is used ONLY as tiebreaker (and asked ONLY on tie situation). Such mode doesn't allow downscale to < 1/2 nodes
  2. Quorum fully driven by Qnetd - Qnetd does it's best to choose largest partition. Not possible in such mode to achieve operation WITHOUT qnetd connection but allows downscale to 1 node. Not all nodes must be able to connect to qnetd as long as at least one in membership is able to talk with qnetd.

## In progress
* Changes in corosync/votequorum:
  * Votequorum isn't able to find out if received hearbeat was generated in "old" membership or "new" one. Change of API to always pass ring_id to API user (qdevice) and from API user back to votequorum.
  * In sync phase to block corosync until votequorum doesn't receive ping from qdevice (actually, idea is to have timeout so it will not block forewer)
  * To achieve previous point, we need working IPC but this is currently blocked on sync. We will allow IPC on sync for (and only for) votequorum.

## Calculations
* Qdevice no votes = number of nodes - 1. So 5 nodes + Qdevice = 5 + 4 = 9 votes

## Packets format
Each packet looks like
- 2 bytes - Type of message
- 4 bytes - Length of message data
- Length of message data - Message data consisting of TLVs

Each TLV looks like
- 4 bytes - Type of option
- 2 bytes - Length of of value field
- Length of value field - Value field (exact value depends on Type of option)

Message types:
- 0 - Ping request
- 1 - Ping reply
- 2 - StartTLS
