[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]
***

# Introduction

## SIP overview
The _Session Initiation Protocol_ (__SIP__) is a text-based application-layer communications protocol for signaling and controlling multimedia communication sessions. The __HPE SIMULAP SIP Plugin__ and a corresponding __SIP__ stack allow you to manage all signaling-related elements of a __SIP__ message exchange.

The key __SIP__ concepts can be summarized as follows:

### SIP message
__SIP__ messages are sent between endpoints to govern establishment, termination and other essential elements of a call. There are two different types of __SIP__ messages: requests and responses.

### Request
A request is a __SIP__ message sent from a client to a server, for the purpose of invoking a particular operation.  
The first line of a request contains a method, defining the nature of the request (for example `INVITE`, `ACK` or `BYE`), and a _Request-URI_, indicating where the request must be sent (for example `user2@server2.com`).

The following lines are a set of header fields (for example `To`, `From`, or `Call-ID`).

The message body is used to convey information about the media session (port numbers, protocols, codecs), and it is encoded in another protocol format, for example, Session Description Protocol (__SDP__).

### Response 
A response is a __SIP__ message sent from a server to a client, for indicating the status of a request sent from the client to the server.

The first line of a response contains a Status-Code (for example, `100`) and a Reason-Phrase (for example, `Trying`). The _Status-Code_ is intended for use by automata, whereas the __Reason-Phrase__ is intended for the human user.  
The header fields and the message body are similar to those in a request.

If the caller sends information about the media session in the body part of the `INVITE` request, the answer must be included in the body part of the 2xx response. If media information is not included in the `INVITE`, the negotiation must be included in the `2xx` response and the `ACK`.

### Transaction 
A __SIP__ transaction consists of a single request and any responses to that request, which include zero or more provisional responses and one or more final responses.

In the case of a transaction where the request was an `INVITE`, the transaction also includes the `ACK` only if the final response was not a `2xx` response. If the response was a `2xx`, the `ACK` is considered as a separate transaction.

### Dialog 
A dialog represents a peer-to-peer __SIP__ relationship between two user agents that persists for some time. The dialog facilitates sequencing of messages between the user agents and proper routing of requests between both of them. The term refers to the signaling part of a call, that is, the process of setting up and controlling a session.

The following __SIP__ methods are related to a new dialog:
* `INVITE`
* `REGISTER`
* `NOTIFY`
* `SUBSCRIBE`
* `REFER`
* `PUBLISH`

### Session
A session is an exchange of data, including voice or video. The term refers to the media part of a call flow. A multimedia session, for example, a multimedia conference, is a set of multimedia senders and receivers and the data streams flowing from senders to receivers.

Multiple dialogs can be involved in the control of a single session.

### Call
A call is an informal term that refers to some communication between peers, generally set up for the purposes of a multimedia conversation. A caller may have connections to a number of callees at a time during a call. The term covers a media session and all the corresponding __SIP__ signaling dialogs.

The following figure shows a normal __SIP__ call flow and the role of some other protocols during the call. The signaling part of the call between user agent A and user agent B contains a single __SIP__ dialog that consists of three __SIP__ transactions.

![Figure 1: Normal SIP call flow](images/BasicCallFlow.png "Figure 1: Normal SIP call flow")
###### Figure 1: Normal SIP call flow

## Supported SIP methods
__HPE SIMULAP SIP Plugin__ supports the following standard __SIP__ methods:
* `ACK`
* `BYE`
* `CANCEL`
* `INVITE`
* `OPTIONS`
* `REGISTER`
* `NOTIFY`
* `SUBSCRIBE`
* `MESSAGE`
* `REFER`
* `INFO`
* `PRACK`
* `UPDATE`
* `PUBLISH`

Even though __SIP__ is a flexible protocol that allows extending the standard list of methods, __HPE SIMULAP SIP Plugin__ does not support this feature in the current release.

## Constraints at SIP stack and SIP application level
The __HPE SIMULAP SIP Plugin__ is closely linked to the SIP stack. Messages sent through an [Apache JMeter][AJ] scenario must be aligned with the __SIP__ protocol.  Call flow and routing headers must be configured according to __SIP__ RFCs.

[IETF's RFC #3261](https://tools.ietf.org/html/rfc3261) defines dialog, transaction, and the routing management of __SIP__ messages at the stack level. If you develop a scenario that does not comply to these specifications, the call flow cannot be successfully simulated, because the __SIP__ stack does not allow the sending of non-compliant messages through the network. For example, the final response to an `INVITE` request cannot be sent if the __SIP__ server does not use the default `5060` local port, and the destination port for the `ACK` is not specified in the Contact header of the final response message.

However, if an error is caused by a __SIP__ header that is related to the application part, for example, the _Call-Info_ header, the __SIP__ stack allows the sending of the message, and the error is managed by the remote application and by the scenario itself. Media session information in the message body can also cause a similar error. The stack allows the sending of the message, but if no media format is supported by the server, it can refuse the call on its own.

As for request and response message headers, the same constraints apply to the [Apache JMeter][AJUM] scenarios that apply to the __SIP__ stack API:
* The `Request-URI`, `From`, and `To` headers are mandatory to fill when sending a __SIP__ method related to a new dialog (that is, when sending `INVITE`, `REGISTER`, `NOTIF`, `SUBSCRIBE`, `REFER`, or `PUBLISH` requests).  
Other mandatory headers are set automatically if you do not define them in the scenario.
  * _CSeq_ is initialized to `1`, and then incremented by `1` for further requests.
  * _Call-ID_ is set to an opaque token by the stack.
  * _Max-Forwards_ is set to `10`.
  * _Via_ is set using the __SIP__ node configuration parameters.
* For all the other __SIP__ methods, no headers are mandatory to fill when sending a request.
* For __SIP__ responses, no headers are mandatory to fill (except for the Contact header in final responses to `INVITE` requests if the local port is not `5060`).

***
[PREVIOUS CHAPTER][P] | [TOC][T] | [NEXT CHAPTER][N]

[P]: <Home> (Return to previous chapter)
[T]: <Home#contents> (See the table of content)
[N]: <Chapter-2-SIP-JMeter-elements> (Go to the next chapter)

[AJ]: <http://jmeter.apache.org> "Apache JMeter"
[AJUM]: <http://jmeter.apache.org/usermanual/index.html> "Apache JMeter User Manual"