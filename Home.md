SIP Plugin User Documentation
=
Reference Guide
===

Release 1.0, January 2018

# Contents

* [List of tables](#list-of-tables)
* [List of figures](#list-of-figures)
* [Preface](#preface)
  * [About this guide](#about-this-guide)
  * [Audience](#audience)
  * [Document history](#document-history)
  * [Where to get more information](#where-to-get-more-information)
  * [Conventions](#conventions)
  * [Starting HPE SIMULAP](#starting-hpe-simulap)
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
* [Chapter 3: Interaction between SIP nodes, samplers, and peer nodes](Chapter-3-Interaction-between-SIP-nodes\,-samplers\,-and-peer-nodes)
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

# List of tables

* [Table 1: Document history](#table-1-document-history)

# List of figures

# Preface

## About this guide
This guide provides information about the operation of the __HPE SIMULAP SIP Plugin__.

## Audience
This guide is intended for testers and test scenario developers.  
The reader is assumed to be familiar with the following topics and tools:
* Apache JMeter basics
* Operating System (Linux) administration
* SIP

## Document history

###### Table 1: Document history

| Product version | Published |
|---|---|
| HPE SIMULAP 1.0 | February 2018 |

## Where to get more information
See [HPE SIMULAP and related products Wiki documents](Home).  
See [Official JMeter documentation](http://jmeter.apache.org/usermanual/).

## Conventions
See [SIMULAP documentation conventions](https://github.hpe.com/SIMULAP/simulap-core-documentation/wiki/Conventions#simulap-documentation-conventions).

## Starting HPE SIMULAP
See [Starting HPE SIMULAP](https://github.hpe.com/SIMULAP/simulap-core-documentation/wiki/Starting--HPE--SIMULAP).

***
[NEXT CHAPTER](SIP--User--Documentation--Chapter--1)
