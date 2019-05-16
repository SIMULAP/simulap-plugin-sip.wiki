[PREVIOUS CHAPTER](Chapter-4-Dialog-management-and-transaction-identification) | [TOC](Home#Contents) | [NEXT CHAPTER](Chapter-6-Adding-and-configuring-SIP-samplers)
***

# Adding and configuring SIP nodes

Add the _SIP node_ element to your _Test Plan_ as you add other _Config Elements_ in JMeter. Define the _SIP Node_ name, _SIP Node_ context parameters, and _SIP Stack_ endpoint parameters.

## Adding SIP nodes to the Test Plan

###### Procedure
1. Start __apache JMeter__ in GUI mode.
2. Right-click _Test Plan_ and select _Add_ → _Config Element_ → _SIP node_.  
You can emulate several network elements by adding several __SIP nodes_ to the _Test Plan_.

## Configuring SIP nodes

###### Procedure
1. Add a label and a name for the SIP node.
  * Name  
Add the label that appears in the Test Plan tree structure. This field is not mandatory but it is recommended to fill it.
  * Comment  
Add a short description of the _SIP node_. This field is not mandatory.
  * Node name  
Add the SIP node name that must be referenced in other elements of the Test Plan. This string must be unique among all configuration elements in the Test Plan.
2. Configure the global SIP node context parameters in the Stack parameters box.
  * traffic type
    * Select the `FUNCTIONAL` option to use the SIP node in functional mode.
    * Select the `PERFORMANCE` option to use the SIP node in performance mode.

> __NOTE__: For more details on traffic type, see SIP node traffic types on page 17.

* Automatic answer delay (only used in _Performance_ mode)  
Delay in milliseconds when an incoming request is automatically answered. This property is used only in performance mode.
* SIP message reception timeout  
Specify the __SIP__ message reception timeout in milliseconds. The default value is `5000` milliseconds. If a sampler that is configured to check the reception of a specific request or response cannot find the message immediately in the reception queue, it waits until this timeout period before reporting that the message was not received.

> __NOTE__: The default value of 5000 milliseconds is used by the node even if the SIP message reception timeout field is empty.

* Session max life time  
Add the maximum lifetime for SIP messages in milliseconds. The default value is 30000 milliseconds. You can use a variable here, for example, $(session-life-time).

> __IMPORTANT__: This field is very important to avoid local dialog leakage in case of a remote application issue.

* outbound proxy of the SIP Stack : ipaddress:port/transport  
If you want to specify an outbound proxy, select Edit from the drop-down menu, and add the address of the outbound proxy between the simulated element and the SIP network. The format is `<ipaddress>:<port>/<transport>` where `<transport>` refers to the transport layer used for the connection.

3. Configure the _SIP Stack endpoint_ parameters.
* _local IP address_  
Add a specific _local IP address_ or use a variable.
* _localPort_  
Add a specific _local port_ or use a variable.
* _transport layer_  
Select the `UDP`, `TCP` or `SCTP` communication protocol as the transport layer for the SIP connection.
* _Header name_  
Select the header name to be used to identify a call in case of incoming calls.
  * `To`
  * `From`
  * `Request-URI`

Depending on the service you want to test, you can sort the incoming calls based on the `To`, `From` or `Request-URI` header value.

***
[PREVIOUS CHAPTER](Chapter-4-Dialog-management-and-transaction-identification) | [TOC](Home#Contents) | [NEXT CHAPTER](Chapter-6-Adding-and-configuring-SIP-samplers)