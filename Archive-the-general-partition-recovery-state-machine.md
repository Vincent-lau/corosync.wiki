There are 4 events of the partition recovery algorithm. These events are functions contained in the service handler data structure. They are executed by the synchronization system whenever a network partitions or merges.
#### init

When the init function is called for a service handler, all of the current state should be recorded in a replica of the state. This replica may have to be deleted, or the original state restored, so it is helpful to maintain a replica instead. The algorithm forms a the new service state in the replica created by this function.
#### process

The process event is responsible for executing synchronization. This event will return a state as to whether it has completed or not. This allows for synchronization to be interrupted and recontinue when the Totem message queue buffer is full. The process event will be called again by the synchronization service if requesed to do so by the return variable returned in process.
#### abort

The abort event occurs when during partition recovery a new configuration change occurs. The purpose of the abort event is to release all of the state information stored in the replica of state created by the init and process functions.
#### activate

The activate event occurs once all nodes have indicated that process has no more information to process. Further activate isn't called until all of those messages are delivered to the service handler. Once activate is called, the node should make the replica of state that has been built into the primary storage of state information for the service handler.
