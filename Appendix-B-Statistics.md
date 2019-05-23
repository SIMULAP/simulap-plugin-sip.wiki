[PREVIOUS CHAPTER][P] | [TOC][C]
***

# Statistics
In functional mode, statistics are provided to evaluate _SIP_ node event activity.

> __NOTE__: This statistics are managed by [JAVASimon library](https://github.com/virgo47/javasimon).

## Collector
Statistics data must be collected by a mechanism based on the same library.

## Data
All following statistics are aggregated at any level for a range a of time.

### Coverage

For each defined _SIP_ node, it is provided:

### counters: 
Successful (`.success`) or failed events (`.error`) and their related _Status-Code_ are counted for:
* inbounding requests: `counter.sip_node.inbound.request`
* inboundind answers: `counter.sip_node.inbound.answer`
* outbounding requests: `counter.sip_node.outbound.request`
* outbounding answers: `counter.sip_node.outbound.answer`

### measures

A response time (`measure.sip.responsetime`) is available for each _SIP_ method handled by the node.

### Output

Statistics collection provides an output file:

```
...
< No sample data available yet >
...
```

***
[PREVIOUS CHAPTER][P] | [TOC][C]

[P]: <Appendix-A-Logs-and-Traces> (Return to previous chapter)
[C]: <Home#contents> (See the table of content)