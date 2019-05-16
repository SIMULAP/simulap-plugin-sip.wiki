[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]
***

# Adding and configuring SIP samplers

Add [SIPCommandSampler elements][SSCS] to your [Test Plan][AJTP] as you add other sampler elements in [Apache JMeter][AJ]. After defining the sampler name, _SIP node name_, and command direction, specify a request method or response code and the __SIP__ message parameters that you want to send or check (depending on command direction).

To add a [SIPCommandSampler][SSCS], right-click a [Thread Group][AJTG] and select __Add__ → __Sampler__ → __SIPCommandSampler__.

Depending on the fact whether a command is sent or received by the [SIP node][SSNE], [SIPCommandSampler][SSCS] behavior is different:
* For a command to be sent, each GUI defined header is added in the __SIP__ message and sent along with the GUI defined
body part.
* For a command to be received, the __HPE SIMULAP SIP Plugin__ checks that this command is received. Besides, for the __SIP__ body part and for each __SIP__ message header filled in the GUI, a comparison is done to check if what is received in the message is the same as what is filled in the GUI.

## Related concepts
See [Samplers, Listeners, and Assertions on page 14][SSJES] page.  
[SIPCommandSampler][SSCS] is a [samplers][AJSE] that can be added to [Thread Groups][AJTG] in [Apache JMeter][AJ]. Sampler results can be displayed through [Apache JMeter native elements][AJUMCR], for example, through [Listener elements][AJLE].

See [Timers on page 15][SSJET] page.  
[Timers][AJTE], like [Constant Timer][AJCT], are native JMeter elements that are used to delay the time when a specific sampler is processed. Timers are processed before the sampler they are added to.

See [Dialog management and transaction identification][SDTS] page.  
This plug-in allows you to handle dialog IDs and transaction IDs locally in a logical manner. Logical IDs are mapped to the real IDs that are created by the stack.

## Sending a request

### Before you begin
Start [Apache JMeter][AJ] in GUI mode, then add and configure a [SIP node element][SSNE] in your [Test Plan][AJTP].

### Procedure
1. Add a [SIPCommandSampler element][SSCS] to a [Thread Group][AJTG] in your [Test Plan][AJTP].
2. In the _Nam_e field, add the label that you want to appear in the [Test Plan][AJTP] tree structure and in the result tree, for example, `Node1 sends Invite`.
3. In the _Sip Node Name_ field, specify the reference name of the [SIP node][SSNE] that is responsible for sending the request. If you are unsure, check the _Node name_ parameter of the appropriate [SIP node config element][SSNE].
4. Select `Send`.
5. If you are sending an `INVITE`, and you want to reuse the same dialog for another call later in the scenario, select `ResetCall`.

Use this option, for example, if you want to simulate an error case, where:
  * In the first `INVITE`, the `To` header is not correct and the message is sent to a wrong destination.
  * In the second `INVITE`, the appropriate destination is specified.
6. Select `Request`.
7. Select a _SIP__ method from the first drop-down menu, for example, `INVITE`.

> __NOTE__: The drop-down list contains the SIP methods defined in the SIP specifications. You cannot specify other SIP methods than what is included in the list.

The following __SIP__ methods are related to a new dialog:
  * `INVITE`
  * `REGISTER`
  * `NOTIFY`
  * `SUBSCRIBE`
  * `REFER`
  * `PUBLISH`
  
8. Select a logical dialog ID from the second drop-down menu, for example, `Dial1`.  
The local logical dialog ID is mapped to the real dialog identifiers that are sent through the network. Use the same logical dialog ID throughout the SIP dialog while managing outgoing and incoming messages.

9. Select a logical transaction ID from the third drop-down menu, for example, `trans1`.  
The logical transaction ID is mapped to the branch parameter value created by the SIP stack when sending the message. Use this logical transaction ID when checking the reception of the response to this specific request later in the dialog.

10. Fill the __SIP__ message headers for the request.
a) Select a header from the drop-down list, and click __Add__.
The drop-down list contains the header field-names defined in the SIP specifications. If nothing is selected from the drop-down list, when you click __Add__, an empty line is added to the list of headers, and you must double-click the Header name field to specify the header name. For example, Request-URI must be added with this method.

> __NOTE__: You can add multiple headers.

b) Double-click the Header value field for the headers that you do not want to leave empty, and specify a value for each of them.
c) Use the Up and Down buttons to change the location of a selected header.
The following headers are mandatory to fill for new dialogs:
  * `Request-URI`
  * `From`
  * `To`
  
There are no mandatory headers for the following __SIP__ Methods:
* `Re INVITE`
* `PRACK`
* `ACK`
* `INFO`
* `UPDATE`
* `OPTIONS`
* `MESSAGE`
* `CANCEL`
* `BYE`

If the request belongs to an existing dialog, parameters are reused from the initial `INVITE` message based on the dialog ID and transaction ID selected in the preceding steps.
11. Scroll down to the Sip Body part field, and specify media information in SDP or another appropriate protocol format.
12. Start the scenario.

###### Related concepts
See [Adding and configuring SIP nodes][SSNE] page.

Add the [SIP node element][SSNE] to your [Test Plan][AJTP] as you add other [Config Elements][AJCE] in JMeter. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

## Checking the reception of a specific response

###### Before you begin
Start [Apache JMeter][AJ] in GUI mode, then add and configure a [SIP node element][SSNE] in your [Test Plan][AJTP].

###### Procedure
1. Add a [SIPCommandSampler element][SSCS] to a [Thread Group][AJTG] in your [Test Plan][AJTP].
2. In the _Name_ field, add the label that you want to appear in the [Test Plan](AJTP] tree structure and in the result tree, for example, `Node1 receives 100 Trying`.
3. In the _Sip Node Name_ field, specify the reference name of the [SIP node][SSNE] that is expected to receive the response.

If you are unsure, check the Node name parameter of the appropriate [SIP node config element][SSNE].
4. Select Receive.
5. If the reception of this response is optional, select Optional.

For example, you can use this option if you expect a `100` or a `180` provisional response.

The reception timeout field allows you to specify a reception timeout in milliseconds for this specific sampler. If the sampler cannot find the message immediately in the reception queue, it waits until this timeout period before reporting that the message was not received.

> __IMPORTANT__: This parameter overwrites the global SIP message reception timeout parameter of the [SIP node](SSNE] that is associated with the sampler. For example, you can specify a shorter reception timeout for `100` and `180` provisional responses.

6. Select Response.
7. Specify a __SIP__ _Status-Code_ in the Which response code field.  
Do not specify the _Reason-Phrase_ in this field. You can indicate the _Reason-Phrase_ in the Name field to give a clear overview of the purpose of the sampler within the [Test Plan][AJTP].

8. Select a logical dialog ID from the second drop-down menu, for example, `Dial1`.  
The local logical dialog ID is mapped to the real dialog identifiers that are sent through the network. Use the same logical dialog ID throughout the SIP dialog while managing outgoing and incoming messages.

9. Select a logical transaction ID from the third drop-down menu, for example, `trans1`.  
The logical transaction ID is mapped to the branch parameter value created by the __SIP__ stack when sending the message.  
Use the same logical transaction ID that was selected for the corresponding [SIPCommandSampler][SSCS] request sent earlier in the dialog.

10. Fill the __SIP__ message headers that you want to check in the incoming response.
a) Select a header from the drop-down list, and click __Add__.  
The drop-down list contains the header field-names defined in the SIP specifications. If nothing is selected from the drop-down list, when you click __Add__, an empty line is added to the list of headers, and you must double-click the Header name field to specify the header name. For example, Request-URI must be added with this method.

> __NOTE__: You can add multiple headers.

b) Double-click the Header value field for the headers that you do not want to leave empty, and specify a value for each of them.
c) Use the Up and Down buttons to change the location of a selected header.

Check the Header name parameter of the corresponding [SIP node config element][SSNE], and make sure you fill the appropriate one from the following headers:
  * `To`
  * `From`
  * `Call-ID`

> NOTE__: No other headers are mandatory to fill when checking the reception of __SIP__ responses. If no other headers are filled, parameters are reused from the initial `INVITE` message based on the dialog ID and transaction ID selected in the preceding steps.

11. If you want to validate the body part of the received __SIP__ message, scroll down and specify media information in __SDP__ or another appropriate protocol format in the Sip Body part field.

> __NOTE__: The SIPCommandSampler element cannot be used to validate only certain parts of the body of a received __SIP__ message. The sampler compares what is filled in the GUI with the complete body part of the received message, and if they are not identical, the sampler reports an error.

12. Start the scenario.

###### Related concepts
See [Adding and configuring SIP nodes][SSNE] page.

Add the [SIP node element][SSNE] to your [Test Plan][AJTP] as you add other [Config Elements][AJCE] in [Apache JMeter][AJ]. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

## Checking the reception of a specific request

###### Before you begin
Start [Apache JMeter][AJ] in GUI mode, then add and configure a [SIP node element][SSNE] in your [Test Plan][AJTP].

###### Procedure
1. Add a [SIPCommandSampler][SSCS] element to a Thread Group in your [Test Plan][AJTP].
2. In the _Name_ field, add the label that you want to appear in the [Test Plan][AJTP] tree structure and in the result tree, for example, `Node1 receives Invite`.
3. In the _Sip Node Name_ field, specify the reference name of the [SIP node][SSNE] that is expected to receive the request.

If you are unsure, check the Node name parameter of the appropriate [SIP node config element][SSNE].
4. Select `Receive`.
5. If the reception of this request is optional, select `Optional`.

The reception timeout field allows you to specify a reception timeout in milliseconds for this specific sampler. If the sampler cannot find the message immediately in the reception queue, it waits until this timeout period before reporting that the message was not received.

> __NOTE__: This parameter overwrites the global SIP message reception timeout parameter of the SIP node that is associated with the sampler.

6. Select Request.
7. Select a __SIP__ method from the first drop-down menu, for example, `INVITE`.

**NOTE**: The drop-down list contains the SIP methods defined in the SIP specifications. You cannot specify other SIP methods than what is included in the list.
8. Select a logical dialog ID from the second drop-down menu, for example, `Dial1`.

The local logical dialog ID is mapped to the real dialog identifiers that are sent through the network. Use the same logical dialog ID throughout the SIP dialog while managing outgoing and incoming messages.
9. Select a logical transaction ID from the third drop-down menu, for example, `trans1`.

The logical transaction ID is mapped to the branch parameter value created by the SIP stack when sending the message.

Use the same logical transaction ID when sending a response to this specific request later in the dialog.
10. Fill the SIP message headers that you want to check in the incoming request.
  * Select a header from the drop-down list, and click __Add__.  
The drop-down list contains the header field-names defined in the SIP specifications. If nothing is selected from the drop-down list, when you click __Add__, an empty line is added to the list of headers, and you must double-click the Header name field to specify the header name. For example, Request-URI must be added with this method.

> __NOTE__: You can add multiple headers.

  * Double-click the Header value field for the headers that you do not want to leave empty, and specify a value for each
of them.
  * Use the Up and Down buttons to change the location of a selected header.

Check the Header name parameter of the corresponding [SIP node config element][SSNE], and make sure you fill the appropriate one from the following headers:
    * `To`
    * `From`
    * `Call-ID`

> __NOTE__: No other headers are mandatory to fill when checking the reception of SIP request. If the expected request belongs to an existing dialog, parameters are reused from the initial INVITE message based on the dialog ID and transaction ID selected in the preceding steps.

11. If you want to validate the body part of the received SIP message, scroll down and specify media information in SDP or another appropriate protocol format in the Sip Body part field.

> __NOTE__: The [SIPCommandSampler][SSCS] element cannot be used to validate only certain parts of the body of a received SIP message. The sampler compares what is filled in the GUI with the complete body part of the received message, and if they are not identical, the sampler reports an error.

12. Start the scenario.

###### Related concepts
See [Adding and configuring SIP nodes][SSNE] page.

Add the [SIP node element][SSNE] to your [Test Plan][AJTP] as you add other [Config Elements][AJCE] in [Apache JMeter][AJ]. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

## Sending a response to a request

###### Before you begin
Start [Apache JMeter][AJ] in GUI mode, then add and configure a [SIP node element][SSNE] in your [Test Plan][AJTP].

> __NOTE__: You can send an answer only if you received a request before.

###### Procedure
1. Add a [SIPCommandSampler][SSCS] element to a Thread Group in your [Test Plan][AJTP].
2. In the _Name_ field, add the label that you want to appear in the [Test Plan][AJTP] tree structure and in the result tree, for example, `Node1 sends 100 Trying`.
3. In the _Sip Node Name_ field, specify the reference name of the [SIP node][SSNE] that is responsible for sending the response.

If you are unsure, check the Node name parameter of the appropriate [SIP node config element][SSNE].
4. Select `Send`.
5. Select `Response`.
6. Specify a __SIP__ _Status-Code_ in the _Which_ response code field.  
Do not specify the _Reason-Phrase_ in this field. You can indicate the _Reason-Phrase _in the Name field to give a clear overview of the purpose of the sampler within the Test Plan.

7. Select a logical dialog ID from the second drop-down menu, for example, `Dial1`.  
The local logical dialog ID is mapped to the real dialog identifiers that are sent through the network. Use the same logical dialog ID throughout the __SIP__ dialog while managing outgoing and incoming messages.

8. Select a logical transaction ID from the third drop-down menu, for example, `trans1`.  
The logical transaction ID is mapped to the branch parameter value created by the SIP stack when sending the message.  
Use the same logical transaction ID that was selected for the corresponding request received earlier in the dialog.

9. Fill the __SIP__ message headers for the request.
  * Select a header from the drop-down list, and click __Add__.  
The drop-down list contains the header field-names defined in the SIP specifications. If nothing is selected from the drop-down list, when you click __Add__, an empty line is added to the list of headers, and you must double-click the Header name field to specify the header name. For example, _Request-URI_ must be added with this method.

> __NOTE__: You can add multiple headers.

  * Double-click the Header value field for the headers that you do not want to leave empty, and specify a value for each of them.
  * Use the Up and Down buttons to change the location of a selected header.

> __NOTE__: No headers are mandatory in __SIP__ responses. However, if the local port is not the default __SIP__ `5060`, you must specify a destination for the `ACK` in the _Contact_ header. If no headers are filled, parameters are reused from the initial `INVITE` message based on the dialog ID and transaction ID selected in the preceding steps.

10. Scroll down to the __Sip__ Body part field, and specify media information in __SDP__ or another appropriate protocol format.
11. Start the scenario.

### Related concepts
See [Adding and configuring SIP nodes][SSNE] page.  
Add the [SIP node element][SSNE] to your Test Plan as you add other [Config Elements][AJCE] in [Apache JMeter][AJ]. Define the _SIP Node name_, _SIP Node context_ parameters, and _SIP Stack endpoint_ parameters.

***
[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]

[P]: <Chapter-5-Adding-and-configuring-SIP-nodes> (Return to previous chapter)
[T]: <Home#contents> (See the table of content)
[N]: <Chapter-7-Result-structure-produced-by-SIP-specific-samplers> (Go to the next chapter)

[AJ]: <http://jmeter.apache.org/> "Apache JMeter"
[AJCE]: <http://jmeter.apache.org/usermanual/component_reference.html#config_elements> "Apache JMeter Configuration Elements"
[AJCT]: <http://jmeter.apache.org/usermanual/component_reference.html#Constant_Timer> "Apache JMeter Constant Timer"
[AJLE]: <http://jmeter.apache.org/usermanual/component_reference.html#listeners> "Apache JMeter Listener Elements"
[AJSE]: <http://jmeter.apache.org/usermanual/component_reference.html#samplers> "Apache JMeter Sampler Elements"
[AJTE]: <http://jmeter.apache.org/usermanual/component_reference.html#timers> "Apache JMeter Timer Elements"
[AJTG]: <http://jmeter.apache.org/usermanual/component_reference.html#Thread_Group> "Apache JMeter Thread Group"
[AJTP]: <http://jmeter.apache.org/usermanual/component_reference.html#Test_Plan> "Apache JMeter Test Plan"
[AJUMCR]: <http://jmeter.apache.org/usermanual/component_reference.html> "Apache JMeter Component Reference"

[SSJES]: <Chapter-2-SIP-JMeter-elements#samplers-listeners-and-assertions> "HPE SIMULAP JMeter Samplers, Listeners and Assertions elements"
[SSJET]: <Chapter-2-SIP-JMeter-elements#timers> "HPE SIMULAP JMeter Timer elements"
[SDTS]: <Chapter-4-Dialog-management-and-transaction-identification> "Dialog management and transaction identification"
[SSCS]: <Chapter-6-Adding-and-configuring-SIP-samplers> "HPE SIMULAP SIPCommandSampler"
[SSNE]: <Chapter-5-Adding-and-configuring-SIP-nodes> "HPE SIMULAP SIP Node"