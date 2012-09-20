Services are defined by service handlers and messages described in include/ipc_SERVICE.h. These two peices of information are used by the executive to dispatch the correct messages to the correct receipients.
### the service handler structure

A service is added by defining a structure defined in exec/service.h. The structure is a little daunting:

    struct libais_handler {
            int (*libais_handler_fn) (void *conn, void *msg);
            int response_size;
            int response_id;
            enum openais_flow_control flow_control;
    };

The response_size, response_id, and flow_control for a library handler are used for flow control. A response message will be sent to the library of the size response_size, with the header id of response_id if the totem message queue is full. Some library APIs may not need to block in this condition (because they don't have to use totem), so they should specify OPENAIS_FLOW_CONTROL_NOT_REQUIRED in the flow control field.

The libais_handler_fn is a function to be called when the library handler is requested to be executed.

    struct openais_exec_handler {
            void (*exec_handler_fn) (void *msg, unsigned int nodeid);
            void (*exec_endian_convert_fn) (void *msg);
    };

The exec_handler_fn is a function to be called when the executive handler is requested to execute.

The exec_endian_convert_fn is a function to be called to convert the endianess of the executive message. Note messages are not stored in big or little endian format before transmit. Instead they are transmitted in either big endian or little endian depending on the byte order of the transmitter and converted to the host machine order on receipt of the message.

    struct openais_service_handler {
            unsigned char *name;
            unsigned short id;
            unsigned int private_data_size;
            int (*lib_init_fn) (void *conn);
            int (*lib_exit_fn) (void *conn);
            struct openais_lib_handler *lib_service;
            int lib_service_count;
            struct openais_exec_handler *exec_service;
            int (*exec_init_fn) (struct objdb_iface_ver0 *);
            int (*config_init_fn) (struct objdb_iface_ver0 *);
            void (*exec_dump_fn) (void);
            int exec_service_count;
            void (*confchg_fn) (
                    enum totem_configuration_type configuration_type,
                    unsigned int *member_list, int member_list_entries,
                    unsigned int *left_list, int left_list_entries,
                    unsigned int *joined_list, int joined_list_entries,
                    struct memb_ring_id *ring_id);
            void (*sync_init) (void);
            int (*sync_process) (void);
            void (*sync_activate) (void);
            void (*sync_abort) (void);
    };

name is the name of the service.

id is the identifier of the service.

private_data_size is the size of the private data used by the connection which the library and executive handlers can reference.

lib_init_fn is the function executed when a library connection is made to the service handler.

lib_exit_fn is the function executed when a library connection is exited either because the application closed the file descriptor, or the OS closed the file descriptor. lib_service is an array of openais_lib_handler data structures which define the library service handler.

lib_service_count is the number of elements in lib_service.

exec_service is an array of openais_exec_handler data structures which define the executive service handler.

exec_init_fn is a function used to initialize the executive service. This is only called once.

config_init_fn is called to parse config files and populate the object database.

exec_dump_fn is called when SIGUSR2 is sent to the executive to dump the current state of the service.

exec_service_count is the number of entries in the exec_service array.

confchg_fn is called every time a configuration change occurs.

sync_init is called when the service should begin synchronization.

sync_process is called to process synchronization messages.

sync_activate is called to activate the current service synchronization.

sync_abort is called to abort the current service synchronization.
### flow control

The totem protocol includes flow control so that it doesn't send too many messages when the network is completely full. But the library can still send messages to the executive much faster then the executive can send them over totem. So the library relies on the group messaging flow control to control flow of messages sent from the library. If the totem queues are full, no more messages may be sent, so the executive in ipc.c automatically detects this scenario and returns an SA_ERR_TRY_AGAIN error.

When a library gets SA_ERR_TRY_AGAIN, the library may either retry, or return this error to the user if the error is allowed by the API definitions. The other information is critical to ensuring that the library reads the correctmessage and size of message. Make sure the libais_handler matches the messages used in the handler function.
dynamically linking the service handler plugin

The service handler needs some special magic to dynamically be linked into openais.

    /*
     * Dynamic loader definition
     */
    static struct openais_service_handler *clm_get_service_handler_ver0 (void);
    
    static struct openais_service_handler_iface_ver0 clm_service_handler_iface = {
            .openais_get_service_handler_ver0       = clm_get_service_handler_ver0
    };
    static struct lcr_iface openais_clm_ver0[1] = {
            {
                    .name                   = "openais_clm",
                    .version                = 0,
                    .versions_replace       = 0,
                    .versions_replace_count = 0,
                    .dependencies           = 0,
                    .dependency_count       = 0,
                    .constructor            = NULL,
                    .destructor             = NULL,
                    .interfaces             = NULL
            }
    };

    static struct lcr_comp clm_comp_ver0 = {
            .iface_count                    = 1,
            .ifaces                         = openais_clm_ver0
    };

    static struct openais_service_handler *clm_get_service_handler_ver0 (void)
    {
            return (&clm_service_handler);
    }

    __attribute__ ((constructor)) static void clm_comp_register (void) {
            lcr_interfaces_set (&openais_clm_ver0[0], &clm_service_handler_iface);
    
            lcr_component_register (&clm_comp_ver0);
    }

Once this code is added (substitute the word clm for the service being implemented), the service will be loaded if its in the default services list.

The default service list is specified in service.c:default_services. If creating an external plugin, there are configuration parameters which may be used to add your plugin into the openais scanning of plugins.
### Connection specific information

Every connection may have specific connection information. If private_data is greater then zero for the service handler, memory will be allocated for the service. This is used to allow each library connection to maintain private state to that connection. The private data for a connection can be retrieved by adding the following code to the top of the function:

    struct service_pd service_pd = (struct service_pd *)openais_conn_private_data_get (conn);

where service is the name of the service implemented and conn is the connection information likely passed into the library handler or stored in a message_source structure for later use by an executive handler.
sending responses to the api

A message is sent to the library from the executive message handler using the function:

    extern int openais_conn_send_response (void *conn_info, void *msg,
            int mlen);

conn_info is passed into the library message handler or stored in the executive message. This member describes the connection to send the response.

msg is the message to send mlen is the length of the message to send

Keep in mind that struct res_message should be at the beginning of the response message so that it follows the style used in the rest of openais.
deferring response to an executive message

The message source structure is used to store information about the source of a message so a later executive message can respond to a library request. In a library handler, the source field should be set up with:

    message_source_set (&req_exec_ZZZZZZZ.source, conn);
    totempg_groups_mcast (req_exec_ZZZZZZZ)

In this case conn_info is passed into the library message handler. Then the executive message handler determines if this processor is responsible for responding:

    if (message_source_is_local (conn)) {
            openais_conn_send_response ();
    }

### Using totempg

To send a message to every processor and the local processor for self delivery according to virtual synchrony semantics.

The totempg interface supports multiple users at one time and if you need to use a full totempg interface (defined in totempg.h) please ask for assistance on the mailing list mailing list, send your patches. Significant time has been spent designing openais, and even more time debugging it. There are people that can help you debug problems, especially around things like message delivery.

Submit patches early to get feedback, especially around things like parallel style. Parallel style is very important to ensure maintainability by the openais community.
