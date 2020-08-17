Adding and configuring SIP nodes
===

[PREVIOUS CHAPTER][P] | [TOC][C] | [NEXT CHAPTER][N]
***

Add the [SIP node element][SSNE] to your [Test Plan][AJTP] as you add other [Config Elements][AJCE] in JMeter. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

# Adding SIP nodes to the Test Plan

##### Procedure
1. Start [Apache JMeter][AJ] in GUI mode.
2. Right-click [Test Plan][AJTP] and select __Add__ → __Config Element__ → __SIP node__.  
You can emulate several network elements by adding several [SIP nodes][SSNE] to the [Test Plan][AJTP].

# Configuring SIP nodes

##### Procedure
1. Add a label and a name for the SIP node.
    *_ Name_  
Add the label that appears in the Test Plan tree structure. This field is not mandatory but it is recommended to fill it.
  * _Comment_  
Add a short description of the [SIP nodes][SSNE]. This field is not mandatory.
  * _Node name_  
Add the _SIP node name_ that must be referenced in other elements of the [Test Plan][AJTP]. This string must be unique among all configuration elements in the [Test Plan][AJTP].
2. Configure the global [SIP nodes][SSNE] context parameters in the Stack parameters box.
  * _traffic type_
    * Select the `FUNCTIONAL` option to use the [SIP nodes][SSNE] in functional mode.
    * Select the `PERFORMANCE` option to use the [SIP nodes][SSNE] in performance mode.

> __NOTE__: For more details on traffic type, see [SIP node traffic types](Chapter-3-Interaction-between-SIP-nodes,-samplers,-and-peer-nodes#sip-node-traffic-types) page.

* _Automatic answer delay_ (only used in _Performance_ mode)  
Delay in milliseconds when an incoming request is automatically answered. This property is used only in performance mode.
* _SIP message reception timeout_  
Specify the __SIP__ message reception timeout in milliseconds. The default value is `5000` milliseconds. If a sampler that is configured to check the reception of a specific request or response cannot find the message immediately in the reception queue, it waits until this timeout period before reporting that the message was not received.

> __NOTE__: The default value of 5000 milliseconds is used by the node even if the SIP message reception timeout field is empty.

* _Session max life time_  
Add the maximum lifetime for SIP messages in milliseconds. The default value is `30000` milliseconds. You can use a variable here, for example, `<$(session-life-time)>`.

> __IMPORTANT__: This field is very important to avoid local dialog leakage in case of a remote application issue.

* outbound proxy of the SIP Stack : ipaddress:port/transport  
  If you want to specify an outbound proxy, select Edit from the drop-down menu, and add the address of the outbound proxy between the simulated element and the SIP network. The format is `<ipaddress>:<port>/<transport>` where `<transport>` refers to the transport layer used for the connection.

* Ignore retransmission for non reliable answers

  If you want to specify an Ignore retransmission for non-reliable answers, select Edit from the drop-down menu.

  * Select the `Yes` option to use the forked non-reliable response is a retransmission and retransmission are ignored
  * Select the `No` option to use the forked non-reliable response is a retransmission and retransmission are not ignored

* Ignore retransmission for reliable answers

  If you want to specify an Ignore retransmission for reliable answers, select Edit from the drop-down menu

  * Select the `Yes` option to use the  forked reliable response is a retransmission and retransmission are ignored
  * Select the `No` option to use the forked reliable response is a retransmission and retransmission are not ignored

- Automatic queues cleanup

  If you want to specify an Automatic queues cleanup, select Edit from the drop-down menu

  - Select the `Yes` option to use the dialog list (sessions) are cleaned when SIP node state(before start of scenario’s) is ready
  - Select the `No` option to use the dialog list (sessions) are not cleaned when SIP node state(before start of scenario’s) is ready

3. Configure the _SIP Stack endpoint_ parameters.
* _local IP address_  
  Add a specific _local IP address_ or use a variable.

* _localPort_  
  Add a specific _local port_ or use a variable.

* _transport layer_  
  Select the `UDP`, `TCP` or `SCTP` communication protocol as the transport layer for the SIP connection.

* Maximum number of SIP connections

  Max number of simultaneous TCP connections handled by stack

* Is caching of SIP connections enabled

  This parameter is not used

* _Header name_  
Select the header name to be used to identify a call in case of incoming calls.
  
  * `To`
  * `From`
  * `Request-URI`

Depending on the service you want to test, you can sort the incoming calls based on the `To`, `From` or `Request-URI` header value.

***
[PREVIOUS CHAPTER][P] | [TOC][C] | [NEXT CHAPTER][N]

[P]: <SIP--User--Documentation--Chapter--4> "Return to previous chapter"
[C]: <Home#contents> "See the table of content"
[N]: <SIP--User--Documentation--Chapter--6> "Go to the next chapter"

[AJ]: <http://jmeter.apache.org/> "Apache JMeter"
[AJCE]: <http://jmeter.apache.org/usermanual/component_reference.html#config_elements> "Apache JMeter Configuration Elements"
[AJTP]: <http://jmeter.apache.org/usermanual/component_reference.html#Test_Plan> "Apache JMeter Test Plan"

[SSNE]: <SIP--User--Documentation--Chapter--5> "HPE SIMULAP SIP Node"