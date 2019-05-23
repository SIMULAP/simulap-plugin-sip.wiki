[PREVIOUS CHAPTER][P] | [TOC][C] | [NEXT][N]
***

# Logs and Traces
[Apache JMeter][AJ] can be used with `ERROR`, `WARN`, `INFO`, or `DEBUG` log level settings.

| __Level__ | __Description__ |
|---|---|
| `ERROR` | Reports if there is an internal problem with plug-in. |
| `WARN` | Provides a log file that is less detailed than `ERROR`, `INFO`, or `DEBUG`. |
| `INFO` | Describes the main steps that occur during sampler execution with no additional information required for troubleshooting. |
| `DEBUG` | Provides a detailed log with information required for troubleshooting. If you need help from the HPE SIMULAP SIP Plugin support team, change the log level to `DEBUG` and send the log file to the support team. `DEBUG` mode gives the support team enough information to understand the problem and resolve it. |

The _SIP_ stack logger can be set too.

## As system property
Into the system.properties file, add:

```
gov.nist.javax.sip.TRACE_LEVEL=<LOG_LEVEL>
```

## As user defined variables

Add 2 _User Defined Variables_ into your [Test Plan][AJTP]:

| __Name__ | __Value__ |
|---|---|
| _debugLevel_ | `<LOG_LEVEL>` |
| _stackloglevel_ | `<LOG_LEVEL>` |

> __NOTE__: defining such user defined variable overrides system property's value.

***
[PREVIOUS CHAPTER][P] | [TOC][C] | [NEXT][N]

[P]: <Chapter-7-Result-structure-produced-by-SIP-specific-samplers> (Return to previous chapter)
[C]: <Home#contents> (See the table of content)
[N]: <Appendix-B-Statistics> (Go to next Chapter)

[AJ]: <http://jmeter.apache.org/> "Apache JMeter"
[AJTP]: <http://jmeter.apache.org/usermanual/component_reference.html#Test_Plan> "Apache JMeter Test Plan"