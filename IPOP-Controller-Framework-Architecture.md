## IPOP Controller Framework Architecture

### Introduction

With  the current implementation of the IPOP controller, extending and create custom controllers is a difficult task and sometimes intimidating for the end users. To make the process of creating a custom controller easy, a new controller framework is being developed. The new controller framework allows the users to create their own controllers by simply plugging in the required modules, each performing various functions of an IPOP controller(e.g. IP address translation, topology management, routing, multicasting).


### Components

The new controller framework has 2 major components:
* **Controller Framework (CFx):**

  Controller Framework performs various tasks associated with loading, maintaining and coordinating the      execution of the controller modules. The responsibilities of the CFx are:
  * Initializing the controller (Creating sockets, making initializing TincanAPI calls etc.)
  * Dynamically load the controller modules
  * Ensuring cross controller configuration and version compatibility
  * Enforce Inter CM dependencies
  * Facilitate Inter Modular communication

* **Controller Modules (CMs):**

  Each controller module performs a different core function of the controller. Examples of CMs:

  * AddressMapper
  * LinkManager
  * TincanListener
  * BaseTopologyManager
  * Monitor
  * Logger
  * Watchdog etc

### Inter Modular Communication
In many cases, a CM might need data/services from another CM. In such cases, the CMs need a way to communicate with each other. The objective of IMC, within the context of the IPOP controller system, is to facilitate in a structured and coordinated fashion, the processing of operations or requests that require action within more than a single module.

This communication is achieved with the help of an ADT (Abstract Data Type) called **Controller Brokered Task (CBT)**. A CM creates a CBT whenever it needs data/service from another module. A CBT completely defines the task that the recipient CM is to perform. Structure of the CBT is as follows:

* Unique ID
* Initiator
* Recipient
* Action
* Data

The CMs do not directly send the CBT to the recipient. Instead, the CMs send the CBT to the CFx and the CFx is responsible to deliver the CBT to the appropriate destination CM. After processing the CBT, the recipient CM might notify the initiator CM by sending a modified CBT to the source CM via the CFx. With this mechanism, any CM is capable of doing the following:

* Receive a request to perform a task
* Requests services from other modules, 
* Get notification of their completion

Let this strategy be illustrated with the following use case where we consider a routing module (multihop), a topology module and a link management module. The link management module provides the basic operations of establishing and trimming links as well as maintaining link status data. Link management may opt to never initiate any operation on its own, only servicing request from a topology module. Alternatively, it may also monitor it’s links and clean up links to unresponsive nodes. A topology module at startup may attempt to build its topology creating and sending CBTs to the link manager. Additionally, the topology will need to respond to changes in network conditions and modify its active set of links. Here, the CFx would deliver a CBT indicating that a node is no longer directly accessible and the module would respond by restructuring its topology.
<br/><br/>
The routing module leverages the infrastructure of the topology and link management layers but it does not necessarily need to directly invoke their facilities. Multi-hop routing is influenced by the nature of the underlying topology. If the topology allowed unlimited direct links then there would be very little routing to be done. It is when no direct link to a node exist in the overlay network that multi-hop is invoked. The CFx is notified of a packet being sent to an IP address which is not known (no link). The CFx creates a CBT for this event and delivers it to the multi-hop routing (MHR) module. MHR will perform discovery by communicating with other peer MHR modules and then attempt to either send the packet to its destination or fail it as undeliverable. This communication would be done using CBTs to the CFx to Tincan.

### Technical Details

  * **CFX.py:**<br/><br/>
    The CFx parses config given by the user (from config.json), and then initializes the controller by creating the controller sockets and making initialization TincanAPI calls like register_svc(), set_cb_endpoint(), set_local_ip() etc. After parsing the config file, the CFx dynamically loads all the listed CMs, by creating their objects and respective CFxHandles(explained later), using importlib. The CMs can specify their dependencies and the CFx will make sure that the dependencies of a module are loaded before the module gets itself loaded. The CFx can also detect circular dependencies. The CFx also facilitates IMC and acts as an intermediate for inter modular communication. The CFx exposes a submitCBT() function to the CFxHandle, which allows the CM to issue a CBT to a CM from which it requires services/data.

    Lastly, the CFx also waits for shutdown signals, and ensures graceful termination of the controller modules. This is achieved by creating a signal handler using the signal library.

  * **CFxHandle.py**<br/>
    
    The CFx creates a CFxHandle object for every controller module as explained previously. CFxHandle is basically an interface between the CM and CFx. The CFxHandle maintains the CBT queue of the CM. CFxHandle creates a different thread where the processCBT() function is called in daemon mode to process the CBTs present in the queue. processCBT() function takes a CBT as a parameter which is given by the CFxHandle by pulling out an element from the CBT queue. The CFxHandle also creates a different thread to execute the timer_method() of a CM at a given frequency. The CFxHandle exposes two functions: submitCBT(), and createCBT() to the CMs to issue a CBT and create a CBT respectively. The CFx initializes the CFxHandles which inturn initialize the CMs.

  * **CBT.py**
    
    This module contains the CBT class. createCBT() calls make an object of this class and returns it to the CM. The constructor of the CBT class takes in the fields also optionally. The unique ID of the CBT is generated using uuid.uuid4()

  * **ControllerModule.py**

    This module contains the abstract class ControllerModule, which all the Controller Modules should inherit, forcing them to override processCBT(), initialize() and terminate().

  *  **Controller Modules**

    All the controller modules must inherit from the Abstract Base Class ControllerModule and override processCBT(), initialize(), timer_method() and terminate() functions. If the CM doesn’t need any timer functionality, it can simply “pass” the implementation of the timer_method().

  * **config.json**

    This file contains configuration for the CFx as well as the Controller Modules. The CFx parses this file and dynamically loads all the CMs listed in the file. Each module gets its configuration as a parameter in the constructor when the object is created. 

    If the CM requires a method to be repeatedly called, it can make use of the timer functionality and also can specify the frequency (in secs) at which the method should be called. 

    If the CM requires the CFx to wait for it to process its current CBT before terminating, it can set the joinEnabled value to True. If this value is not set to True, the CM threads are stopped as soon as the CFx terminates.

    A CM can also specify the dependencies by setting the value of 'dependencies' parameter. The CFx will ensure that the dependencies are loaded before the module gets loaded. The CFx loads the CMs specified in the config file from top to bottom.

    This a sample config shown below:
    ```
{
    "CFx": {
        "xmpp_username": "",
        "xmpp_password": "",
        "xmpp_host": "jabber.ru",
        "ip4": "192.168.5.1",
        "ip4_mask": 24,
        "stat_report": true,
        "tincan_logging": 0,
        "controller_logging": "DEBUG"
    },
    "TincanListener" : {
        "joinEnabled": true,
        "dependencies": ["Logger"]
    },
    "Logger": {
        "joinEnabled": true
    },
    "TincanDispatcher": {
        "joinEnabled": true,
        "dependencies": ["Logger"]
    },
    "Monitor": {
        "timer_interval": "15",
        "joinEnabled": true,
        "dependencies": ["Logger"]
    },
    "BaseTopologyManager": {
        "timer_interval": "15",
        "joinEnabled": true,
        "dependencies": ["Logger"]
    },
    "LinkManager": {
        "joinEnabled": true,
        "dependencies": ["Logger"]
    },
    "AddressMapper": {
        "joinEnabled": true,
        "dependencies": ["Logger"]
    }
}
```    