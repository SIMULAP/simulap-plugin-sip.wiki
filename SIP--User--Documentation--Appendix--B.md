Statistics
===

[PREVIOUS CHAPTER][P] | [TOC][C]
***

In functional mode, statistics are provided to evaluate __SIP__ node event activity.

> __NOTE__: This statistics are managed by [JAVASimon library](https://github.com/virgo47/javasimon).

# Collector
Statistics data must be collected by a mechanism based on the same library.

# Data
All following statistics are aggregated at any level for a range a of time.

## Coverage

For each defined __SIP__ node, it is provided:

## counters
Successful (`.success`) or failed events (`.error`) and their related _Status-Code_ are counted for:
* inbounding requests: `counter.sip_node.inbound.request`
* inboundind answers: `counter.sip_node.inbound.answer`
* outbounding requests: `counter.sip_node.outbound.request`
* outbounding answers: `counter.sip_node.outbound.answer`

## measures

A response time (`measure.sip.responsetime`) is available for each __SIP__ method handled by the node.

## Output

Statistics collection provides an output file:

```
...
< No sample data available yet >
...
```

***
[PREVIOUS CHAPTER][P] | [TOC][C]

[P]: <SIP--User--Documentation--Appendix--A> (Return to previous chapter)
[C]: <Home#contents> (See the table of content)