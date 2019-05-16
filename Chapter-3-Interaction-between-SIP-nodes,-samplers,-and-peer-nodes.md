[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]
***

# Interaction between SIP nodes, samplers, and peer nodes

A _SIP node_ configuration element is responsible for creating and configuring the connection to the __SIP__ network.

For each connection to the __SIP__ network, a separate _SIP node_ element must be defined in __apache JMeter__. For example, when __apache JMeter_ is used to simulate services running on an IN platform, a separate __SIP__ node element is needed for each simulated service.

The _SIP node_ context within the _SIP node_ configuration element is responsible for the following processes:
* Managing the physical connection to the __SIP__ network
* Receiving and storing incoming __SIP__ messages
* Sending __SIP__ messages based on _SIPCommandSampler_ requests

Local IP address and local port are defined at the SIP node level, and the whole network can be accessed from the node.  
Routing is done based on the parameters defined at sampler level.

### Related concepts
Dialog management and transaction identification in SIMULAP on page 19

__Apache JMeter__ allows you to handle dialog IDs and transaction IDs locally in a logical manner. Logical IDs are mapped to the real IDs that are created by the stack.

## SIP node traffic types
__SIP__ nodes can be used in functional and performance mode. Depending on traffic type configuration, messages are handled differently by the _SIP node_.

### Functional mode

* Incoming requests are stored in the _SIP node_ context. A sampler needs to be added to the Thread Group to check the reception of a specific request and another sampler needs to be added to send a response.
* Incoming responses are matched with the corresponding transaction. A sampler needs to be added to check the reception of a specific response.

![Figure 2: Handling of SIP messages in functional mode](images/FunctionalMode.png "Figure 2: Handling of SIP messages in functional mode")
###### Figure 2: Handling of SIP messages in functional mode

### Performance mode

* Incoming requests are answered automatically.
* Incoming responses are discarded.

## The purpose of performance mode ! To be refactored !
Use performance mode if you want to send a lot of messages in asynchronous mode, for example, for the performance or overload test of a remote server.

Do not use this traffic type if complex answers are expected by the remote system after initiating a dialog remotely. The content of automatic answers provided by the _SIP node_ is acknowledgement.

In asynchronous mode, the traffic rate is completely independent from the answer time.

***
[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]

[P]: <Chapter-2-SIP-JMeter-elements> (Return to previous chapter)
[T]: <Home#contents> (See the table of content)
[N]: <Chapter-4-Dialog-management-and-transaction-identification> (Go to the next chapter)
