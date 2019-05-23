
SIP Plug-in User Documentation
=
Reference Guide
===

[TOC][C] | [NEXT CHAPTER][N]
***

`Revision 1.1, May 2019`

# Preface

## About this guide
This guide provides information about the operation of the __HPE SIMULAP SIP Plugin__.

## Audience
This guide is intended for testers and test scenario developers.  
The reader is assumed to be familiar with the following topics and tools:
* [Apache JMeter][AJUM] basics
* _SIP_ protocol

## Document history

###### Table 1: Document history

| Revision | Published |
|---|---|
| 1.0 | February 2018 |
| 1.1 | May 2019 |

## Where to get more information
See [Official JMeter documentation](http://jmeter.apache.org/usermanual/).

## Documentation conventions
The documents use the following symbolic conventions:

| Convention | Description |
|------------|-------------|
| `Fixed width text` | Used for file paths, file names, file contents, computer inputs or outputs, and program code. |
| __Bold text__ | Indicates emphasized text and navigation options in user interfaces. Multi-level menu paths also contain the → sign; for example, __Start__ → __Settings__ → __Control Panel__. |
| [Blue text]() | Indicates internal cross-references to sections, table or figure titles, or external references to web resources. |
| `<angle brackets>` | Indicates generic variable names that must be substituted by real values or strings. |
| _Italicized text_ | Used for book or document titles, parameters, terms, and replaceable text. |
| <blockquote>__IMPORTANT__:</blockquote> | Indicates essential information to explain a concept or to complete a task. |
| <blockquote>__NOTE__:</blockquote> | Indicates additional information to emphasize or supplement important points of the main text. |
| <blockquote>__TIP__:</blockquote> | Provides helpful hints for completing a task. A tip might provide an alternative method for completing the task that precedes it. |

The documents use the following style conventions for procedures:

| Subsection title | Description |
|------------------|-------------|
| __Before you begin__ | Describes prerequisites of the procedure. |
| __About this task__ | Provides background information on the procedure. |
| __Procedure__ | Lists the procedure steps in sequence. A paragraph after a procedure step in the Procedure section states either of the following information: <ul><li>Additional information on the procedure step.</li><li>Example on how to operate the procedure step.</li><li>Results after the procedure step is performed.</li></ul> |
| __Results__ | Result to achieve after the steps in the Procedure section are completed. |
| __What to do next__ | What to do after the procedure is completed. |
| __Example__ | Provides an example, or use case reference on the procedure. |

The documents use the following style conventions for related information at the end of sections:

| Subsection title | Description |
|------------------|-------------|
| __Related tasks__ | Contains links to related procedures of the document. |
| __Related concepts__ | Contains links to related sections with conceptual information. |
| __Related references__ | Contains links to related sections with reference information. |
| __Related information__ | Provides external references to web resources. |

# Contents

* [List of tables](#list-of-tables)
* [List of figures](#list-of-figures)
* [Chapter 1: Introduction](Chapter-1-Introduction)
  * [SIP overview](Chapter-1-Introduction#sip-overview)
  * [Supported SIP methods](Chapter-1-Introduction#supported-sip-methods)
  * [Constraints at SIP stack and SIP application level](Chapter-1-Introduction#constraints-at-sip-stack-and-sip-application-level)
* [Chapter 2: JMeter elements](Chapter-2-SIP-JMeter-elements)
  * [Config Elements](Chapter-2-SIP-JMeter-elements#config-elements)
  * [Thread Groups](Chapter-2-SIP-JMeter-elements#thread-groups)
  * [Pre Processors](Chapter-2-SIP-JMeter-elements#pre-processors)
  * [Samplers, Listeners and Assertions](Chapter-2-SIP-JMeter-elements#samplers-listeners-and-assertions)
  * [Logic Controllers](Chapter-2-SIP-JMeter-elements#logic-controllers)
* [Chapter 3: Interaction between SIP nodes, samplers, and peer nodes](Chapter-3-Interaction-between-SIP-nodes\,-samplers-and-peer-nodes)
  * [SIP node traffic types](Chapter-3-Interaction-between-SIP-nodes\,-samplers\,-and-peer-nodes#sip-node-traffic-types)
  * [The purpose of performance mode](Chapter-3-Interaction-between-SIP-nodes\,-samplers\,-and-peer-nodes#the-purpose-of-performance-mode--to-be-refactored-)
* [Chapter 4: Dialog management and transaction identification](Chapter-4-Dialog-management-and-transaction-identification)
  * [Dialog ID management](Chapter-4-Dialog-management-and-transaction-identification##dialog-id-management)
  * [Transaction ID management](Chapter-4-Dialog-management-and-transaction-identification#transaction-id-management)
  * [SIP message exchange examples](Chapter-4-Dialog-management-and-transaction-identification#sip-message-exchange-examples)
  * [Intertwined dialogs](Chapter-4-Dialog-management-and-transaction-identification#intertwined-dialogs)
  * [Early media call flow with intertwined transactions](Chapter-4-Dialog-management-and-transaction-identification#early-media-call-flow-with-intertwined-transactions)
* [Chapter 5: Adding and configuring SIP nodes](Chapter-5-Adding-and-configuring-SIP-nodes)
  * [Adding SIP nodes to the Test Plan](Chapter-5-Adding-and-configuring-SIP-nodes#adding-sip-nodes-to-the-test-plan)
  * [Configuring SIP nodes](Chapter-5-Adding-and-configuring-SIP-nodes#configuring-sip-nodes)
* [Chapter 6: Adding and configuring SIP samplers](Chapter-6-Adding-and-configuring-SIP-samplers)
  * [Sending a request](Chapter-6-Adding-and-configuring-SIP-samplers#sending-a-request)
  * [Checking the reception of a specific response](Chapter-6-Adding-and-configuring-SIP-samplers#checking-the-reception-of-a-specific-response)
  * [Checking the reception of a specific request](Chapter-6-Adding-and-configuring-SIP-samplers#checking-the-reception-of-a-specific-request)
  * [Sending a response to a request](Chapter-6-Adding-and-configuring-SIP-samplers#sending-a-response-to-a-request)
* [Chapter 7: Result structure produced by SIP specific samplers](Chapter-7-Result-structure-produced-by-SIP-specific-samplers)
  * [Checking sampler result structure in GUI mode](Chapter-7-Result-structure-produced-by-SIP-specific-samplers#checking-sampler-result-structure-in-gui-mode)
  * [Checking the result structure in command line mode](Chapter-7-Result-structure-produced-by-SIP-specific-samplers#checking-the-result-structure-in-command-line-mode)
  * [Opening result XML files in GUI mode](Chapter-7-Result-structure-produced-by-SIP-specific-samplers#opening-result-xml-files-in-gui-mode)
* [Appendix A: Logs and Traces](Appendix-A-Logs-and-Traces)
* [Appendix B: Statistics](Appendix-B-Statistics)

# List of tables

* [Table 1: Document history](#table-1-document-history)

# List of figures

* [Figure 1: Normal SIP call flow](Chapter-1-Introduction#figure-1-normal-sip-call-flow)
* [Figure 2: Handling of SIP messages in functional mode](Chapter-3-Interaction-between-SIP-nodes,-samplers,-and-peer-nodes#figure-2-handling-of-sip-messages-in-functional-mode)
* [Figure 3: Dialog ID and transaction ID management for intertwined dialogs](Chapter-4-Dialog-management-and-transaction-identification#figure-3-dialog-id-and-transaction-id-management-for-intertwined-dialogs)
* [Figure 4: Dialog ID and transaction ID management for an early media call flow](Chapter-4-Dialog-management-and-transaction-identification#figure-4-dialog-id-and-transaction-id-management-for-an-early-media-call-flow)

***
[TOC][C] | [NEXT CHAPTER][N]

[N]: <Chapter-1-Introduction> (Go to the next chapter)
[C]: <Home#contents> (See the table of content)

[AJ]: <http://jmeter.apache.org/> "Apache JMeter"
[AJAE]: <http://jmeter.apache.org/usermanual/component_reference.html#assertions> "Apache JMeter Assertion Elements"
[AJCE]: <http://jmeter.apache.org/usermanual/component_reference.html#config_elements> "Apache JMeter Configuration Elements"
[AJCT]: <http://jmeter.apache.org/usermanual/component_reference.html#Constant_Timer> "Apache JMeter Constant Timer"
[AJLE]: <http://jmeter.apache.org/usermanual/component_reference.html#listeners> "Apache JMeter Listener Elements"
[AJLCE]: <http://jmeter.apache.org/usermanual/component_reference.html#logic_controllers> "Apache JMeter Logic Controller"
[AJOOC]: <http://jmeter.apache.org/usermanual/component_reference.html#Once_Only_Controller> "Apache JMeter Once Only Controller"
[AJPOPE]: <http://jmeter.apache.org/usermanual/component_reference.html#postprocessors> "Apache JMeter Post Processors"
[AJPRPE]: <http://jmeter.apache.org/usermanual/component_reference.html#preprocessors> "Apache JMeter Pre Processors"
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