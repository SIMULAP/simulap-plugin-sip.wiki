Interaction between SIP nodes, samplers, and peer nodes
===

[PREVIOUS CHAPTER][P] | [TOC][C] | [NEXT CHAPTER][N]
***

A [SIP node configuration element][SSNE] is responsible for creating and configuring the connection to the __SIP__ network.

For each connection to the __SIP__ network, a separate [SIP node element][SSNE] must be defined in [Apache JMeter][AJ]. For example, when [Apache JMeter][AJ] is used to simulate services running on an IN platform, a separate __SIP__ node element is needed for each simulated service.

The [SIP node context][SSNE] context within the [SIP node configuration element][SSNE] is responsible for the following processes:
* Managing the physical connection to the __SIP__ network
* Receiving and storing incoming __SIP__ messages
* Sending __SIP__ messages based on [SIPCommandSampler][SSCS] requests

Local IP address and local port are defined at the [SIP node][SSNE] level, and the whole network can be accessed from the node.  
Routing is done based on the parameters defined at sampler level.

##### Related concepts
See [Dialog management and transaction identification][SDTS] page.  

[Apache JMeter][AJ] allows you to handle dialog IDs and transaction IDs locally in a logical manner. Logical IDs are mapped to the real IDs that are created by the stack.

# SIP node traffic types
[SIP nodes][SSNE] can be used in functional and performance mode. Depending on traffic type configuration, messages are handled differently by the [SIP node][SSNE].

## Functional mode

* Incoming requests are stored in the [SIP node context][SSNE]. A sampler needs to be added to the [Thread Group][AJTG] to check the reception of a specific request and another sampler needs to be added to send a response.
* Incoming responses are matched with the corresponding transaction. A sampler needs to be added to check the reception of a specific response.

![Figure 2: Handling of SIP messages in functional mode](images/FunctionalMode.png "Figure 2: Handling of SIP messages in functional mode")
###### Figure 2: Handling of SIP messages in functional mode

## Performance mode

* Incoming requests are answered automatically.
* Incoming responses are discarded.

# The purpose of performance mode ! To be refactored !
Use performance mode if you want to send a lot of messages in asynchronous mode, for example, for the performance or overload test of a remote server.

Do not use this traffic type if complex answers are expected by the remote system after initiating a dialog remotely. The content of automatic answers provided by the [SIP node][SSNE] is acknowledgement.

In asynchronous mode, the traffic rate is completely independent from the answer time.

***
[PREVIOUS CHAPTER][P] | [TOC][C] | [NEXT CHAPTER][N]

[P]: <SIP--User--Documentation--Chapter--2> (Return to previous chapter)
[C]: <Home#contents> (See the table of content)
[N]: <SIP--User--Documentation--Chapter--4> (Go to the next chapter)

[AJ]: <http://jmeter.apache.org/> "Apache JMeter"
[AJTG]: <http://jmeter.apache.org/usermanual/component_reference.html#Thread_Group> "Apache JMeter Thread Group"

[SDTS]: <SIP--User--Documentation--Chapter--4> "Dialog management and transaction identification"
[SSCS]: <SIP--User--Documentation--Chapter--6> "HPE SIMULAP SIPCommandSampler"
[SSNE]: <SIP--User--Documentation--Chapter--5> "HPE SIMULAP SIP Node"