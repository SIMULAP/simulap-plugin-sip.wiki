[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]
***

# JMeter elements

The following __SIP__ specific elements are available in the GUI when the __SIP__ plug-in is installed:

### SIP node 
A [Config Element][AJCE] that creates and configures the connection to the __SIP__ network.

### SIPCommandSampler 
A Sampler that sends __SIP__ messages through a [SIP node][SSNE] and checks whether a specific __SIP__ message was received by a [SIP node][SSNE]. The following __SIP__ message-related actions are possible:
* Send a request
* Check that a response was received
* Check that a request was received
* Send a response

## Config Elements
[SIP node][SSNE] is a [Config Element][AJCE] that can be added to a Test Plan.

[Config Element][AJCE] is a [Apache JMeter][AJ] configuration element that is started at the beginning of test execution. [Configuration elements][AJCE] store the context that is valid throughout the test execution and this context is shared by all the other [Apache JMeter elements][AJUMCR].

### Related concepts
See [Adding and configuring SIP nodes][SSNE] page.

Add the [SIP node element][SSNE] to your Test Plan as you add other [Config Elements][AJCE] in [Apache JMeter][AJ]. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

### Related information
* http://jmeter.apache.org/usermanual/component_reference.html#config_elements

## Thread Groups
[Thread Group][AJTG] is a [Apache JMeter element][AJUMCR] that can be used to start several test threads with a loop count of one or more for each thread.

Threads perform actions in parallel, completely independently from each other. The only relationship between the threads within a [Thread Group][AJTG] is that a common program is defined for them, but potentially with different parameters.

### Related information
* http://jmeter.apache.org/usermanual/component_reference.html#Thread_Group

## Samplers, Listeners and Assertions
[SIPCommandSampler][SSCS] is a [sampler][AJSE] that can be added to [Thread Groups][AJTG].  Sampler results can be displayed through [Apache JMeter native elements][AJUMCR], for example, through [Listener elements][AJLE].

A thread contains samplers that are executed in sequence. Samplers must be added to the Thread Groups of a Test Plan to have actions that have a result. The scenario continues to run until there is an action to do. This is determined by [Thread Group][AJTG] settings and by sampler settings.

Each sampler returns a result structure that can be used in two ways:
* It can be analyzed and displayed through a [Apache JMeter][AJ] native [Listener element][AJLE], for example, the [View Results Tree element][AJVRT].
* It can be used to extract information after the sampler is executed if a [Apache JMeter][AJ] native [Post Processor element][AJPOPE] or a [Apache JMeter][AJ] native [Assertion element][AJAE] is added to the sampler. For example, if a [Response Assertion element][AJRA] is added by right-clicking the sampler and selecting __Add__ → __Assertions__ → __Response Assertion__.

If the result structure returned by a sampler is related to the sending or reception of a __SIP__ request or response, the __SIP__ message content is included as a string in the response message.

### Related concepts
See [Adding and configuring SIP samplers][SSCS] page.

Add [SIPCommandSampler][SSCS] elements to your Test Plan as you add other [sampler][AJSE] elements in [Apache JMeter][AJ]. After defining the sampler name, _SIP node_ name, and command direction, specify a request method or response code and the SIP message parameters that you want to send or check (depending on command direction).

See [Result structure produced by SIP specific samplers][SSRS] page.

You can check the XML result structure of __SIP__ specific samplers both in GUI and command line mode. You can change the format to __CSV__ but note that the __CSV__ output cannot be opened in GUI mode.

### Related information
* http://jmeter.apache.org/usermanual/component_reference.html#samplers
* http://jmeter.apache.org/usermanual/component_reference.html#View_Results_Tree
* http://jmeter.apache.org/usermanual/component_reference.html#Response_Assertion

## Logic Controllers
[Logic controller][ajLCE], for example, [Transaction Controller][AJTC], [Simple Controller]j[SC], and [Once Only Controller][AJOOC] are native [Apache JMeter elements][AJUMCR] to group samplers within a [Thread Group][AJTG].

It is recommended to use [Logic controller](http://jmeter.apache.org/usermanual/component_reference.html#Transaction_Controller) with [Apache JMeter][AJ] for two reasons:
* The [Test Plan][AJTP] tree structure can provide a clear overview of the test cases and other test elements that are included in the [Test Plan][AJTP]. Use the `Name` and `Comments` fields of the [Logic controller][AJLCE] to define the purpose of each sampler group.
* It is easy to save and reuse a group of samplers.
  * To reuse a group of samplers in another [Test Plan][AJTP], right-click a [Logic controller][AJLCE] in the [Test Plan][AJTP] tree structure, and select `Save Selection As...`.
  * To reuse a group of samplers within the same [Test Plan][AJTP], select a [Logic controller][AJLCE] in the [Test Plan][AJTP] tree structure, press `CTRL-C` to copy, then press `CTRL-V` to paste it somewhere else in the tree structure.

If you define a _Loop Count_ of `2` or more in a [Thread Group][AJTG], but you want to execute some samplers only once per thread, use a [Once Only Controller][AJOOC] instead of a [Simple Controller][AJSC].

### Related information
* http://jmeter.apache.org/usermanual/component_reference.html#Transaction_Controller
* http://jmeter.apache.org/usermanual/component_reference.html#Simple_Controller
* http://jmeter.apache.org/usermanual/component_reference.html#Once_Only_Controller

## Timers
[Timers][AJTE], like [Constant Timer][AJCT], are native [Apache JMeter elements][AJUMCR] that are used to delay the time when a specific sampler is processed. [Timers][AJTE] are processed before the sampler they are added to.

To simulate both the caller and the callee to test a third system, you can use [Constant Timer elements][AJCT] to synchronize the two scenarios. However, it is important to consider the retransmission mechanism defined in the __SIP__ protocol when configuring the timers. If you add timers to samplers that send `100` or `180` __SIP__ response messages at the callee side, it is recommended to specify a small value for the timeout, for example, a thread delay of `100` milliseconds, so that the test scenario is completed fast enough (without generating retransmission of the `INVITE` message on the other side).

The following specific parameters are also related to the timing of scenarios:
* __SIP__ message reception timeout configured at __SIP__ node level
* reception timeout configured at _SIPCommandSampler_ level

### Related concepts
See [Adding and configuring SIP nodes][SSNE] page.

Add the [SIP node element][SSNE] to your [Test Plan][AJTP] as you add other [Config Elements][AJCE] in [Apache JMeter][AJ]. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

See [Adding and configuring SIP samplers][SSCS] page.

Add [SIPCommandSampler elements][SSCS] to your [Test Plan][AJTP] as you add other sampler elements in [Apache JMeter][AJ]. After defining the sampler name, _SIP node_ name, and command direction, specify a request method or response code and the __SIP__ message parameters that you want to send or check (depending on command direction).

### Related information
* http://jmeter.apache.org/usermanual/component_reference.html#timers

***
[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]

[P]: <Chapter-1-Introduction> (Return to previous chapter)
[T]: <Home#contents> (See the table of content)
[N]: <Chapter-3-Interaction-between-SIP-nodes\,-samplers-and-peer-nodes> (Go to the next chapter)

[AJ]: <http://jmeter.apache.org/> "Apache JMeter"
[AJAE]: <http://jmeter.apache.org/usermanual/component_reference.html#assertions> "Apache JMeter Assertion Elements"
[AJCE]: <http://jmeter.apache.org/usermanual/component_reference.html#config_elements> "Apache JMeter Configuration Elements"
[AJCT]: <http://jmeter.apache.org/usermanual/component_reference.html#Constant_Timer> "Apache JMeter Constant Timer"
[AJLE]: <http://jmeter.apache.org/usermanual/component_reference.html#listeners> "Apache JMeter Listener Elements"
[AJLCE]: <http://jmeter.apache.org/usermanual/component_reference.html#logic_controllers> "Apache JMeter Logic Controller"
[AJOOC]: <http://jmeter.apache.org/usermanual/component_reference.html#Once_Only_Controller> "Apache JMeter Once Only Controller"
[AJPOPE]: <http://jmeter.apache.org/usermanual/component_reference.html#post_processors> "Apache JMeter Post Processors"
[AJRA]: <http://jmeter.apache.org/usermanual/component_reference.html#Response_Assertion> "Apache JMeter Response Assertion"
[AJSC]: <http://jmeter.apache.org/usermanual/component_reference.html#Simple_Controller> "Apache JMeter Simple Controller"
[AJSE]: <http://jmeter.apache.org/usermanual/component_reference.html#samplers> "Apache JMeter Sampler Elements"
[AJTC]: <http://jmeter.apache.org/usermanual/component_reference.html#Transaction_Controller> "Apache JMeter Transaction Controller"
[AJTE]: <http://jmeter.apache.org/usermanual/component_reference.html#timers> "Apache JMeter Timer Elements"
[AJTG]: <http://jmeter.apache.org/usermanual/component_reference.html#Thread_Group> "Apache JMeter Thread Group"
[AJTP]: <http://jmeter.apache.org/usermanual/component_reference.html#Test_Plan> "Apache JMeter Test Plan"
[AJUMCR]: <http://jmeter.apache.org/usermanual/component_reference.html> "Apache JMeter Component Reference"
[AJVRT]: <http://jmeter.apache.org/usermanual/component_reference.html#View_Results_Tree> "Apache JMeter View Result Tree Element"

[SSCS]: <Chapter-6-Adding-and-configuring-SIP-samplers> "HPE SIMULAP SIPCommandSampler"
[SSNE]: <Chapter-5-Adding-and-configuring-SIP-nodes> "HPE SIMULAP SIP Node"
[SSRS]: <Chapter-7-Result-structure-produced-by-SIP-specific-samplers> "HPE SIMULAP SIP Result Structure"