The OpenAIS Standards Based Cluster Framework is a cluster-server specific cluster plugin architecture used to create cluster APIs and services. Also included in the project are APIs and services which use the framework.

Usually there are libraries which implement APIs and are linked into the end user application. It is also possible to develop a service without the use of a library.

The libraries request services from the aisexec process, called the AIS executive. The AIS executive uses the Totem protocol stack to communicate within the cluster and execute operations on behalf of the user. Finally the response of the API is delivered once the operation has completed.

          
           --------------------------------------------------
           |   AMF and more services libraries              |
           --------------------------------------------------
           |                      IPC API                   |
           --------------------------------------------------
           |                 openais Executive              |
           |                                                |
           |     +---------+ +--------+ +---------+         |
           |     | Object  | |  AIS   | | Service |         |
           |     | Datbase | | Config | | Handler |         |
           |     | Service | | Parser | | Manager |         |
           |     +---------+ +--------+ +---------+         |
           |     +-------+ +-------+                        |
           |     |  AMF  | | more  |                        |
           |     |Service| |svcs...|                        |
           |     +-------+ +-------+                        |
           |                 +---------+                    |
           |                 |  Sync   |                    |
           |                 | Service |                    |
           |                 +---------+                    |
           |                 +---------+                    |
           |                 |   VSF   |                    |
           |                 | Service |                    |
           |                 +---------+                    |
           | +--------------------------------+ +--------+  |
           | |                 Totem          | | Timers |  |
           | |                 Stack          | |  API   |  |
           | +--------------------------------+ +--------+  |
           |                +-----------+                   |
           |                |   Poll    |                   |
           |                | Interface |                   |
           |                +-----------+                   |
           |                                                |
           -------------------------------------------------

                    Figure 1: openais Architecture

Every application that intends to use openais links with the libais library. This library uses IPC, or more specifically BSD unix sockets, to communicate with the executive. The library is a small program responsible only for packaging the request into a 64 bit aligned message. This message is sent, using IPC, to the executive which then processes it. The library then waits for a response.

The library itself contains very little intelligence. Some utility services are provided:

* create a connection to the executive
* send messages to the executive
* retrieve messages from the executive
* Poll on a fd
* create a handle instance
* destroy a handle instance
* get a reference to a handle instance
* release a reference to a handle instance

When a library connects, it sends via a message, the service type. The service type is stored and used later to determine which executive service handler to access.

Every message sent by the library contains a message identifier. This identifier is indexed into the service handler array of functions which handle each individual message.

A message is uniquely identified by the message handler ID number and the service handler ID number.

When a library sends a message via IPC, the delivery of the message occurs to the proper library message handler. The library message handler is responsible for sending the message via the totem process groups API to all nodes in the system.

This simplifies the library handler significantly. The main purpose of the library handler should be to package the library request into a message that can be sent to all nodes.

The totem process groups API sends the message according to the extended virtual synchrony model. The group messaging interface also delivers the message according to the extended virtual synchrony model. This has several advantages which are described in the virtual synchrony section. One advantage that must be described now is that messages are self-delivered; if a node sends a message, that same message is delivered back to that node.

When an executive message is sent, it contains a message identifier which is composed of the service identifier and the handler function identifier. This identifier is used to uniquely identify a function to handle the message.

The executive message handler contains the main handling code for processing the message. Because of self-delivery, every message can be handled in one place across the entire cluster in the same order. This provides the mechanism to use a complete replicated state machine across the cluster to form operations based upon library requests.

It is possible to use the OpenAIS Standards Based Cluster Framework without having any library, library handler, or applications that link into libraries dedicated to communicating with OpenAIS. These sorts of services have not been developed yet, but an example program could be a tool to manage a pool of virtual IPs across a set of nodes where openais executes. 