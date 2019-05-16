[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]
***

# Result structure produced by SIP specific samplers

You can check the XML result structure of __SIP__ specific samplers both in GUI and command line mode. You can change the format to __CSV__ but note that the __CSV__ output cannot be opened in GUI mode.

###### Related concepts
See [Samplers, Listeners and Assertions][SSJES] page.  
[SIPCommandSampler][SSCS] is a sampler that can be added to [Thread Groups][AJTG]. Sampler results can be displayed through JMeter native elements, for example, through [Listener elements][AJLE].

## Checking sampler result structure in GUI mode

###### About this task
The results structure of a sampler depends on sampler configuration.

###### Procedure
1. Start [Apache JMeter][AJ] in GUI mode.
2. Add and configure a [SIP node element][SSNE] and a corresponding [Thread Group][AJTG] with a [SIPCommandSampler][SSCS] in your [Test Plan][AJTP].
3. Add a [Listener element][AJLE] to your [Test Plan][AJTP].
4. Start the scenario.
5. Click on the [Listener element][AJLE] and check the result.  
If you added the [View Results Tree listener element][AJVRT] to your [Test Plan][AJTP], you can display the following details for [SIPCommandSampler][SSCS] elements:
– Result tree structure: If the sampler is executed without an error, a green icon is shown in the result tree structure. The icon turns red if any of the following conditions apply:
– The sampler itself fails.
– A [Response assertion][AJRA] that is added to the sampler returns an error.
– In the Sampler result tab of the View Results Tree element, the Response message is listed with the result of the sampler.
– If it is executed without an error, the complete text of the sent or received __SIP__ message is included in the Response message field, as shown in the following example:  
It is the response message of a sampler that is configured to send a `200 OK` message. For samplers that are configured to check the reception of a message, the Success string is added to indicate that the messages was received.

```
Response message: SIP/2.0 200 OK
Via: SIP/2.0/UDP 192.168.228.130:6688;branch=z9hG4bK-393831-ef69cd6bd13ea89cc0c334f919f529aa
CSeq: 1 INVITE
Call-ID: mylovelycallidvalue5
From: "TheBguy" <sip:BGuy@human.org>;tag=9876
To: "TheAguy" <sip:AGuy@human.org>;tag=1234
Content-Type: application/sdp
Contact: "The A guy" <sip:AGuy@human.org:6677>
```

– If the sampler fails, the Failure string appears in the Response message field followed by the reason for the error, as shown in the following example:

```
Response message: Failure. differences :
CSeq check failed: CSeq:3 BYE:CSeq: 2UPDATE.
```

It is the response message of a sampler that is configured to check the reception of a __SIP__ message. The first value (`3 BYE`) is the expected value, the second value (`2 UPDATE`) is the received value.

> __NOTE__: If the issue is caused by multiple headers, all the differences are listed.


## Checking the result structure in command line mode

###### Procedure

1. Start JMeter in command line mode with the following command `-l` option:

```
$ jmeter -l {jtl_file}
```

As `<{jtl_file}>`, for example, `result.jtl`.

The result of the scenario execution will be included in this file.

3. Add and configure a [SIP node element][SSNE] and a corresponding Thread Group with a [SIPCommandSampler][SSCS] in your [Test Plan][AJTP] and start the scenario.
4. Open the output file GUI in mode.

## Opening result XML files in GUI mode

###### Procedure
1. Start [Apache JMeter][AJ] in GUI mode and open the Test Plan that the result XML file is associated to.

> __NOTE__: Any [Test Plan][AJTP] can be used for this purpose but it is recommended to open the associated Test Plan because it helps to interpret the results.

2. Add the [View Results Tree Listener][AJVRT] to the [Test Plan][AJTP] and click it.
3. Click Browse and browse for the result file that was saved in XML output format.
4. Select the result file.

###### Results
The result tree structure is displayed in the GUI.

***
[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]

[P]: <Chapter-6-Adding-and-configuring-SIP-samplers> (Return to previous chapter)
[T]: <Home#contents> (See the table of content)
[N]: <Appendix-A-Logs-and-Traces> (Go to the next chapter)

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
[AJUM]: <http://jmeter.apache.org/usermanual/index.html> "Apache JMeter User Manual"
[AJUMCR]: <http://jmeter.apache.org/usermanual/component_reference.html> "Apache JMeter Component Reference"
[AJVRT]: <http://jmeter.apache.org/usermanual/component_reference.html#View_Results_Tree> "Apache JMeter View Result Tree Element"

[SSJE]: <Chapter-2-SIP-JMeter-elements> "HPE SIMULAP JMeter elements"
[SSJES]: <Chapter-2-SIP-JMeter-elements#samplers-listeners-and-assertions> "HPE SIMULAP JMeter Samplers, Listeners and Assertions elements"
[SSJET]: <Chapter-2-SIP-JMeter-elements#timers> "HPE SIMULAP JMeter Timer elements"
[SINS]: <Chapter-3-Interaction-between-SIP-nodes,-samplers,-and-peer-nodes> "Interaction between SIP nodes, samplers, and peer nodes"
[SDTS]: <Chapter-4-Dialog-management-and-transaction-identification> "Dialog management and transaction identification"
[SDTSD]: <Chapter-4-Dialog-management-and-transaction-identification#dialog-id-management> "Dialog ID management"
[SDTST]: <Chapter-4-Dialog-management-and-transaction-identification#transaction-id-management> "Transaction ID management"
[SSNE]: <Chapter-5-Adding-and-configuring-SIP-nodes> "HPE SIMULAP SIP Node"
[SSCS]: <Chapter-6-Adding-and-configuring-SIP-samplers> "HPE SIMULAP SIPCommandSampler"
[SSRS]: <Chapter-7-Result-structure-produced-by-SIP-specific-samplers> "HPE SIMULAP SIP Result Structure"