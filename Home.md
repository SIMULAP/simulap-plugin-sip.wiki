SIP Plug-in User Documentation
=
Reference Guide
===

[TOC][C] | [NEXT CHAPTER][N]
***

`Revision 1.3, August 2020`

# Preface

## About this guide
This guide provides information about the operation of the __HPE SIMULAP SIP Plugin__.

## Audience
This guide is intended for testers and test scenario developers.  
The reader is assumed to be familiar with the following topics and tools:
* [Apache JMeter][AJUM] basics
* __SIP__ protocol

## Document history

| Revision | Published |
|---|---|
| 1.0 | February 2018 |
| 1.1 | May 2019 |
| 1.2 | November 2019 |
| 1.3 | August 2020 |

###### Table 1: Document history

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
* [Chapter 1: Introduction](SIP--User--Documentation--Chapter--1)
  * [SIP overview](SIP--User--Documentation--Chapter--1#sip-overview)
  * [Supported SIP methods](SIP--User--Documentation--Chapter--1#supported-sip-methods)
  * [Constraints at SIP stack and SIP application level](SIP--User--Documentation--Chapter--1#constraints-at-sip-stack-and-sip-application-level)
* [Chapter 2: JMeter elements](SIP--User--Documentation--Chapter--2)
  * [Config Elements](SIP--User--Documentation--Chapter--2#config-elements)
  * [Thread Groups](SIP--User--Documentation--Chapter--2#thread-groups)
  * [Pre Processors](SIP--User--Documentation--Chapter--2#pre-processors)
  * [Samplers, Listeners and Assertions](SIP--User--Documentation--Chapter--2#samplers-listeners-and-assertions)
  * [Logic Controllers](SIP--User--Documentation--Chapter--2#logic-controllers)
* [Chapter 3: Interaction between SIP nodes, samplers, and peer nodes](SIP--User--Documentation--Chapter--3)
  * [SIP node traffic types](SIP--User--Documentation--Chapter--3#sip-node-traffic-types)
  * [The purpose of performance mode](SIP--User--Documentation--Chapter--3#the-purpose-of-performance-mode--to-be-refactored-)
* [Chapter 4: Dialog management and transaction identification](SIP--User--Documentation--Chapter--4)
  * [Dialog ID management](SIP--User--Documentation--Chapter--4#dialog-id-management)
  * [Transaction ID management](SIP--User--Documentation--Chapter--4#transaction-id-management)
  * [SIP message exchange examples](SIP--User--Documentation--Chapter--4#sip-message-exchange-examples)
  * [Intertwined dialogs](SIP--User--Documentation--Chapter--4#intertwined-dialogs)
  * [Early media call flow with intertwined transactions](SIP--User--Documentation--Chapter--4#early-media-call-flow-with-intertwined-transactions)
* [Chapter 5: Adding and configuring SIP nodes](SIP--User--Documentation--Chapter--5)
  * [Adding SIP nodes to the Test Plan](SIP--User--Documentation--Chapter--5#adding-sip-nodes-to-the-test-plan)
  * [Configuring SIP nodes](SIP--User--Documentation--Chapter--5#configuring-sip-nodes)
* [Chapter 6: Adding and configuring SIP samplers](SIP--User--Documentation--Chapter--6)
  * [Sending a request](SIP--User--Documentation--Chapter--6#sending-a-request)
  * [Checking the reception of a specific response](SIP--User--Documentation--Chapter--6#checking-the-reception-of-a-specific-response)
  * [Checking the reception of a specific request](SIP--User--Documentation--Chapter--6#checking-the-reception-of-a-specific-request)
  * [Sending a response to a request](SIP--User--Documentation--Chapter--6#sending-a-response-to-a-request)
* [Chapter 7: Result structure produced by SIP specific samplers](SIP--User--Documentation--Chapter--7)
  * [Checking sampler result structure in GUI mode](SIP--User--Documentation--Chapter--7#checking-sampler-result-structure-in-gui-mode)
  * [Checking the result structure in command line mode](SIP--User--Documentation--Chapter--7#checking-the-result-structure-in-command-line-mode)
  * [Opening result XML files in GUI mode](SIP--User--Documentation--Chapter--7#opening-result-xml-files-in-gui-mode)
* [Appendix A: Logs and Traces](SIP--User--Documentation--Appendix--A)
* [Appendix B: Statistics](SIP--User--Documentation--Appendix--B)

# List of tables

* [Table 1: Document history](#table-1-document-history)

# List of figures

* [Figure 1: Normal SIP call flow](SIP--User--Documentation--Chapter--1#figure-1-normal-sip-call-flow)
* [Figure 2: Handling of SIP messages in functional mode](SIP--User--Documentation--Chapter--3#figure-2-handling-of-sip-messages-in-functional-mode)
* [Figure 3: Dialog ID and transaction ID management for intertwined dialogs](SIP--User--Documentation--Chapter--4#figure-3-dialog-id-and-transaction-id-management-for-intertwined-dialogs)
* [Figure 4: Dialog ID and transaction ID management for an early media call flow](SIP--User--Documentation--Chapter--4#figure-4-dialog-id-and-transaction-id-management-for-an-early-media-call-flow)

***
[TOC][C] | [NEXT CHAPTER][N]

[N]: <SIP--User--Documentation--Chapter--1> "Go to the next chapter"
[C]: <Home#contents> "See the table of content"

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

[SSJE]: <SIP--User--Documentation--Chapter--2> "HPE SIMULAP JMeter elements"
[SSJES]: <SIP--User--Documentation--Chapter--2#samplers-listeners-and-assertions> "HPE SIMULAP JMeter Samplers, Listeners and Assertions elements"
[SSJET]: <SIP--User--Documentation--Chapter--2#timers> "HPE SIMULAP JMeter Timer elements"
[SINS]: <SIP--User--Documentation--Chapter--3> "Interaction between SIP nodes, samplers, and peer nodes"
[SDTS]: <SIP--User--Documentation--Chapter--4> "Dialog management and transaction identification"
[SDTSD]: <SIP--User--Documentation--Chapter--4#dialog-id-management> "Dialog ID management"
[SDTST]: <SIP--User--Documentation--Chapter--4#transaction-id-management> "Transaction ID management"
[SSNE]: <SIP--User--Documentation--Chapter--5> "HPE SIMULAP SIP Node"
[SSCS]: <SIP--User--Documentation--Chapter--6> "HPE SIMULAP SIPCommandSampler"
[SSRS]: <SIP--User--Documentation--Chapter--7> "HPE SIMULAP SIP Result Structure"