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
  * [SIP overview](SIP--User--Documentation--Chapter--1#sip-overview)
  * [Supported SIP methods](SIP--User--Documentation--Chapter--1#sip-methods)
  * [Constraints at SIP stack and SIP application level](SIP--User--Documentation--Chapter--1#sip-stack-constraints)
* [Chapter 2: JMeter elements](Chapter-2-SIP-JMeter-elements)
  * [Config Elements](SIP--User--Documentation--Chapter--2#config-elements)
  * [Thread Groups](SIP--User--Documentation--Chapter--2#thread-groups)
  * [Pre Processors](SIP--User--Documentation--Chapter--2#pre-processors)
  * [Samplers, Listeners and Assertions](SIP--User--Documentation--Chapter--2#samplers-listeners-and-assertions)
  * [Logic Controllers](SIP--User--Documentation--Chapter--2#logic-controllers)
* [Chapter 3: Interaction between SIP nodes, samplers, and peer nodes](Chapter-3-Interaction-between-SIP-nodes\,-samplers\,-and-peer-nodes)
  * [SIP node traffic types](SIP--User--Documentation--Chapter--3)
  * [The purpose of performance mode](SIP--User--Documentation--Chapter--3)
* [Chapter 4: Dialog management and transaction identification](Chapter-4-Dialog-management-and-transaction-identification)
  * [Dialog ID management](SIP--User--Documentation--Chapter--4)
  * [Transaction ID management](SIP--User--Documentation--Chapter--4)
  * [SIP message exchange examples](SIP--User--Documentation--Chapter--4)
  * [Intertwined dialogs](SIP--User--Documentation--Chapter--4)
  * [Early media call flow with intertwined transactions](SIP--User--Documentation--Chapter--4)
* [Chapter 5: Adding and configuring SIP nodes](Chapter-5-Adding-and-configuring-SIP-nodes)
  * [Adding SIP nodes to the Test Plan](SIP--User--Documentation--Chapter--5)
  * [Configuring SIP nodes](SIP--User--Documentation--Chapter--5)
* [Chapter 6: Adding and configuring SIP samplers](Chapter-6-Adding-and-configuring-SIP-samplers)
  * [Sending a request](SIP--User--Documentation--Chapter--6)
  * [Checking the reception of a specific response](SIP--User--Documentation--Chapter--6)
  * [Checking the reception of a specific request](SIP--User--Documentation--Chapter--6)
  * [Sending a response to a request](SIP--User--Documentation--Chapter--6)
* [Chapter 7: Result structure produced by SIP specific samplers](Chapter-7-Result-structure-produced-by-SIP-specific-samplers)
  * [Checking sampler result structure in GUI mode](SIP--User--Documentation--Chapter--7)
  * [Checking the result structure in command line mode](SIP--User--Documentation--Chapter--7)
  * [Opening result XML files in GUI mode](SIP--User--Documentation--Chapter--7)
* [Chapter 8: Variable management](SIP--User--Documentation--Chapter--8)
  * [Configuring the parallel key generator](SIP--User--Documentation--Chapter--8)
  * [Defining static variables in the Test Plan](SIP--User--Documentation--Chapter--8)
  * [Defining properties for test environment specific variables in a user.properties file](SIP--User--Documentation--Chapter--8)
* [Chapter 9: Thread Group synchronization](SIP--User--Documentation--Chapter--9)
  * [Channel size and thread communication types](SIP--User--Documentation--Chapter--9)
  * [Creating the communication framework between Thread Groups](SIP--User--Documentation--Chapter--9)
  * [Configuring a Thread Communicator Client to send information](SIP--User--Documentation--Chapter--9)
  * [Configuring a Thread Communicator Client to receive information](SIP--User--Documentation--Chapter--9)
* [Chapter 10: Logs and traces](SIP--User--Documentation--Chapter--10)
  * [Changing the log level for HPE SIMULAP](SIP--User--Documentation--Chapter--10)
  * [Defining the location for the log file in command line mode](SIP--User--Documentation--Chapter--10)
  * [Accessing log files from preceding test runs](SIP--User--Documentation--Chapter--10)
* [Appendix A: simulap_run command options](SIP--User--Documentation--Appendix--A)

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
