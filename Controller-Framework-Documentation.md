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

This communication is achieved with the help of an ADT called **Controller Brokered Task (CBT)**. A CM creates a CBT whenever it needs data/service from another module. A CBT completely defines the task that the recipient CM is to perform. Structure of the CBT is as follows:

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
    The CFx parses config given by the user (from config.json), and then initializes the controller by creating the controller sockets and making initialization TincanAPI calls like register_svc(), set_cb_endpoint(), set_local_ip() etc. After parsing the config file, the CFx dyamically loads all the listed CMs, using importlib. The CMs can specify their dependencies and the CFx will make sure that the dependencies of a module are loaded before the module gets itself loaded. The CFx can also detect circular dependencies. The CFx also facilitates IMC and acts as an intermediate for inter modular communication. The CFx exposes a submitCBT() function to the CFxHandle(explained later), which allows the CM to issue a CBT to a CM from which it requires services/data.

    Lastly, the CFx also waits for shutdown signals, and ensures graceful termination of the controller modules. This is achieved by creating a signal handler using the signal library.