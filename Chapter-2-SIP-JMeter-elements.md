[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]
***

# SIP JMeter elements

The following __SIP__ specific elements are available in the GUI when the __SIP__ plugin is installed:

### SIP node 
A Config Element that creates and configures the connection to the SIP network.

### SIPCommandSampler 
A Sampler that sends SIP messages through a SIP node and checks whether a specific SIP message was received by a SIP node. The following SIP message-related actions are possible:
* Send a request
* Check that a response was received
* Check that a request was received
* Send a response

## Config Elements
__SIP node__ is a _Config Element_ that can be added to a Test Plan.

_Config Element_ is a __Apache JMeter__ configuration element that is started at the beginning of test execution. Configuration elements store the context that is valid throughout the test execution and this context is shared by all the other __Apache JMeter__ elements.

### Related concepts
Adding and configuring SIP nodes on page 23

Add the _SIP node_ element to your Test Plan as you add other _Config Elements_ in __Apache JMeter__. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

### Related information
http://jmeter.apache.org/usermanual/component_reference.html#config_elements

## Thread Groups
_Thread Group_ is a __Apache JMeter__ element that can be used to start several test threads with a loop count of one or more for each thread.

Threads perform actions in parallel, completely independently from each other. The only relationship between the threads within a Thread Group is that a common program is defined for them, but potentially with different parameters.

### Related information
http://jmeter.apache.org/usermanual/component_reference.html#Thread_Group

## Samplers, Listeners, and Assertions
__SIPCommandSampler__ is a sampler that can be added to Thread Groups.  Sampler results can be displayed through __Apache JMeter__ native elements, for example, through _Listener_ elements.

A thread contains samplers that are executed in sequence. Samplers must be added to the Thread Groups of a Test Plan to have actions that have a result. The scenario continues to run until there is an action to do. This is determined by _Thread Group_ settings and by sampler settings.

Each sampler returns a result structure that can be used in two ways:
* It can be analyzed and displayed through a __Apache JMeter__ native _Listener element_, for example, the _View Results Tree_ element.
* It can be used to extract information after the sampler is executed if a __Apache JMeter__ native Post Processor element or a __Apache JMeter__ native Assertion element is added to the sampler. For example, if a _Response Assertion_ element is added by right-clicking the sampler and selecting _Add_ → _Assertions_ → _Response Assertion_.

If the result structure returned by a sampler is related to the sending or reception of a __SIP__ request or response, the __SIP__ message content is included as a string in the response message.

### Related concepts
Adding and configuring SIP samplers on page 25

Add __SIPCommandSampler__ elements to your Test Plan as you add other sampler elements in __Apache JMeter__. After defining the sampler name, _SIP node_ name, and command direction, specify a request method or response code and the SIP message parameters that you want to send or check (depending on command direction).

Result structure produced by SIP specific samplers on page 32

You can check the XML result structure of __SIP__ specific samplers both in GUI and command line mode. You can change the format to CSV but note that the CSV output cannot be opened in GUI mode.

### Related information
* http://jmeter.apache.org/usermanual/component_reference.html#samplers
* http://jmeter.apache.org/usermanual/component_reference.html#View_Results_Tree
* http://jmeter.apache.org/usermanual/component_reference.html#Response_Assertion

## Logic Controllers
_Logic Controllers_, for example, _Transaction Controller_, _Simple Controller_, and _Once Only Controller_ are native __Apache JMeter_ elements to group samplers within a _Thread Group_.

It is recommended to use _Logic Controllers_ with __Apache JMeter__ for two reasons:
* The _Test Plan_ tree structure can provide a clear overview of the test cases and other test elements that are included in the Test Plan. Use the `Name` and `Comments` fields of the _Logic Controllers_ to define the purpose of each sampler group.
* It is easy to save and reuse a group of samplers.
  * To reuse a group of samplers in another _Test Plan_, right-click a _Logic Controller_ in the Test Plan tree structure, and select Save Selection As....
  * To reuse a group of samplers within the same _Test Plan_, select a _Logic Controller_ in the Test Plan tree structure, press `CTRL-C` to copy, then press `CTRL-V` to paste it somewhere else in the tree structure.

If you define a _Loop Count_ of `2` or more in a _Thread Group_, but you want to execute some samplers only once per thread, use a _Once Only Controller_ instead of a _Simple Controller_.

### Related information
* http://jmeter.apache.org/usermanual/component_reference.html#Transaction_Controller
* http://jmeter.apache.org/usermanual/component_reference.html#Simple_Controller
* http://jmeter.apache.org/usermanual/component_reference.html#Once_Only_Controller

## Timers
_Timers_, for example, _Constant Timer_, are native __Apache JMeter__ elements that are used to delay the time when a specific sampler is processed. _Timers_ are processed before the sampler they are added to.

To simulate both the caller and the callee to test a third system, you can use _Constant Timer_ elements to synchronize the two scenarios. However, it is important to consider the retransmission mechanism defined in the __SIP__ protocol when configuring the timers. If you add timers to samplers that send `100` or `180` __SIP__ response messages at the callee side, it is recommended to specify a small value for the timeout, for example, a thread delay of `100` milliseconds, so that the test scenario is completed fast enough (without generating retransmission of the `INVITE` message on the other side).

The following specific parameters are also related to the timing of scenarios:
* __SIP__ message reception timeout configured at __SIP__ node level
* reception timeout configured at _SIPCommandSampler_ level

### Related concepts
Adding and configuring SIP nodes on page 23

Add the _SIP node_ element to your Test Plan as you add other _Config Elements_ in __Apache JMeter__. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

Adding and configuring SIP samplers on page 25

Add _SIPCommandSampler_ elements to your _Test Plan_ as you add other sampler elements in __Apache JMeter__. After defining the sampler name, _SIP node_ name, and command direction, specify a request method or response code and the __SIP__ message parameters that you want to send or check (depending on command direction).

### Related information
http://jmeter.apache.org/usermanual/component_reference.html#timers

***
[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]

[P]: <Chapter-1-Introduction> (Return to previous chapter)
[T]: <Home#contents> (See the table of content)
[N]: <Chapter-3-Interaction-between-SIP-nodes\,-samplers\,-and-peer-nodes> (Go to the next chapter)
