### adding libraries

The first stage in adding a library to the system is to develop the library. There are several library utility APIs available to the library developer to create libraries. Please use these APIs in your applications if you need their functionality.
#### Version checking

Version checking occurs via a statically declared structure. The structure is defined as follows:

    struct saVersionDatabase {
        int versionCount;
        SaVersionT *versionsSupported;
    };

The versionCount number describes how many entries are in the version database. The versionsSupported member is an array of SaVersionT describing the acceptableversions this API supports.

An api developer specifies versions supported by adding the following C code to the library file:

    /*
     * Versions supported
     */
    static SaVersionT clmVersionsSupported[] = {
            { 'B', 1, 1 },
            { 'b', 1, 1 }
    };

    static struct saVersionDatabase clmVersionDatabase = {
            sizeof (clmVersionsSupported) / sizeof (SaVersionT),
            clmVersionsSupported

After this is specified, the following API is used to check versions:

    SaErrorT
    saVersionVerify (
            struct saVersionDatabase *versionDatabase,
            const SaVersionT *version);

An example usage of this is

        SaErrorT error;

        error = saVersioNVerify (&clmVersionDatabase, version);

The version parameter is a pointer to an SaVersionT passed into the API.

The variable error will return SA_AIS_OK if the version is valid as specified in the version database.
#### Handle Instances

Every handle instance is stored in a handle database. The handle database stores instance information for every handle used by libraries. The system includes reference counting and is safe for use in threaded applications.

The handle database structure is:

    struct saHandleDatabase {
            unsigned int handleCount;
            struct saHandle *handles;
            pthread_mutex_t mutex;
            void (*handleInstanceDestructor) (void *);
    };

handleCount is the number of handles handles is an array of handles mutex is a pthread mutex used to mutually exclude access to the handle db handleInstanceDestructor is a callback that is called when the handle should be freed because its reference count as dropped to zero.

The handle database is defined in a library as follows:

    static void clmHandleInstanceDestructor (void *);
    
    static struct saHandleDatabase clmHandleDatabase = {
            .handleCount                    = 0,
            .handles                        = 0,
            .mutex                          =  PTHREAD_MUTEX_INITIALIZER,
            .handleInstanceDestructor       = clmHandleInstanceDestructor
    };

There is an API to create, reference, and destroy the handle database:

    SaErrorT
    saHandleCreate (
            struct saHandleDatabase *handleDatabase,
            int instanceSize,
            int *handleOut);

Creates an instance of size instanceSize in the handleDatabase paraemter returning the handle number in handleOut. The handle instance reference count starts at the value 1.

    SaErrorT
    saHandleDestroy (
            struct saHandleDatabase *handleDatabase,
            unsigned int handle);

Destroys further access to the handle. Once the handle reference count drops to zero, the database destructor is called for the handle. The handle instance reference count is decremented by 1.

    SaErrorT
    saHandleInstanceGet (
            struct saHandleDatabase *handleDatabase,
            unsigned int handle,
            void **instance);

Gets an instance specified handle from the handleDatabase and returns it in the instance member. If the handle is valid SA_OK is returned otherwise an error is returned. This is used to ensure a handle is valid. Every get call increases the reference count on a handle instance by one.

    SaErrorT
        saHandleInstancePut (
            struct saHandleDatabase *handleDatabase,
            unsigned int handle);

Decrements the reference count by 1. If the reference count indicates the handle has been destroyed, it will then be removed from the database and the destructor called on the instance data. The put call takes care of freeing the handle instance data.
#### Using the Instance System

Create a data structure for the instance, and use it within the libraries to store state information about the instance. This information can be the handle, a mutex for protecting I/O, a queue for queueing async messages or whatever is needed by the API.
#### communicating with the executive

A service connection is created with the following API;

    SaErrorT
    saServiceConnect (
            int *responseOut,
            int *callbackOut,
            enum service_types service);

The responseOut parameter specifies the file descriptor where response messages will be delivered. The callback out parameter describes the file descriptor where callback messages are delivered.

The service specifies the service to use. Messages are sent and received from the executive with the following functions:

    SaAisErrorT saSendMsgRetry (
            int s,
            struct iovec *iov,
            int iov_len);

the s member is the socket to use retrieved with saServiceConnect The iov is the iovector used to send a message. the iov_len is the number of elements in iov.

This sends an IO-vectorized message.

    SaErrorT
    saSendRetry (
            int s,
            const void *msg,
            size_t len,
            int flags);

the s member is the socket to use retrieved with saServiceConnect the msg member is a pointer to the message to send to the service the len member is the length of the message to send the flags parameter is the flags to use with the sendmsg system call

This sends a data blob to the exective.
#### Receiving Messages from the Executive

A message is retrieved from the executive with the following function:

    SaErrorT
    saRecvRetry (
            int s,
            void *msg,
            size_t len,
            int flags);

the s member is the socket to use retrieved with saServiceConnect the msg member is a pointer to the message to receive to the service the len member is the length of the message to receive the flags parameter is the flags to use with the sendmsg system call

A message may be send and a reply waited for. This method is the preferrable method of executing an exchange with the executive. The function is:

    SaAisErrorT saSendMsgReceiveReply (
            int s,
            struct iovec *iov,
            int iov_len,
            void *responseMessage,
            int responseLen

s is the socket to send and receive the response. iov is the iovector to send. iov_len is the number of elements in iov. responseMessage is the data block used to store the response. responesLen is the length of the data block that is expected to be received.

Waiting for a file descriptor using poll system call is done with the api:

    SaErrorT saPollRetry (
    
          struct pollfd *ufds,
          unsigned int nfds,
          int timeout);

where the parameters are the standard poll parameters.

Messages can be received out of order searching for a specific message id with:
#### Defining Messages

Please follow the style of the messages. It makes debugging much easier if parallel style is used.

An service should be added to service_types enumeration in ipc_gen or in the case of an external project, a number should be registered with the project. If you wish to register an external project number, please send mail to mailto@openais@lists.osdl.org.

    enum service_types {
    
          EVS_SERVICE = 0,
          CLM_SERVICE = 1,
          AMF_SERVICE = 2,
          CKPT_SERVICE = 3,
          EVT_SERVICE = 4,
          LCK_SERVICE = 5,
          MSG_SERVICE = 6,
          CFG_SERVICE = 7,
          CPG_SERVICE = 8

    };

These are the request CLM message identifiers:

Each library should have an ipc_APINAME.h file placed in the include directory.. It should define request types and response types.

An example request definition can be found below:

    enum req_clm_types {
            MESSAGE_REQ_CLM_TRACKSTART = 0,
            MESSAGE_REQ_CLM_TRACKSTOP = 1,
            MESSAGE_REQ_CLM_NODEGET = 2,
            MESSAGE_REQ_CLM_NODEGETASYNC = 3


An example response definition can be found below:

    enum res_clm_types {
            MESSAGE_RES_CLM_TRACKCALLBACK = 0,
            MESSAGE_RES_CLM_TRACKSTART = 1,
            MESSAGE_RES_CLM_TRACKSTOP = 2,
            MESSAGE_RES_CLM_NODEGET = 3,
            MESSAGE_RES_CLM_NODEGETASYNC = 4,
            MESSAGE_RES_CLM_NODEGETCALLBACK = 5
    };

A request header should be placed at the front of every message sent by the library. The header is defined in ipc_gen.h and is shown below:

    typedef struct {
            int size __attribute__((aligned(8)));
            int id __attribute__((aligned(8)));
    } mar_req_header_t __attribute__((aligned(8)));

There is also a response message header which should start headers every response message:

    typedef struct {
            int size; __attribute__((aligned(8)))
            int id __attribute__((aligned(8)));
            SaAisErrorT error __attribute__((aligned(8)));
    } mar_res_header_t __attribute__((aligned(8)));

the error parameter is used to pass errors from the executive to the library, including SA_ERR_TRY_AGAIN for flow control, which is described later.

This is the MESSAGE_REQ_CLM_TRACKSTART message id above:

    struct req_clm_trackstart {
            mar_req_header_t header;
            SaUint8T trackFlags;
            SaClmClusterNotificationT *notificationBufferAddress;
            SaUint32T numberOfItems;
    };

The saClmClusterTrackStart api should create this message and send it to the executive.

A response should be sent by the service handler and the library API should respond to the user appropiately.
Summary

* Avoid doing anything tricky in the library itself. Let the executive handler do all of the work of the system. minimize what the API does.
* Once an api is developed, it must be added to the makefile. Just add a line for the file to EXECOBJS build line.
* protect I/O send/recv with a mutex.
* always look at other libraries when there is a question about how to do something. It has likely been thought out in another library.

