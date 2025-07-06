In a multi-tenant Rails app, I would like for the tenant id to be a resource attribute rather than just a plain attribute.  

(As I understand it, Loki cannot turn plain attributes into indexed labels, it can only do so for resource attributes.) 

I attempted to 'lift' the attribute (`fruit` in this case in my example app) up to the resource level using a transform processor:

```
processors:
  batch: {}
  transform:
    error_mode: propagate
    log_statements:
    - context: log
      statements:
        - set(resource.attributes["fruit"], attributes["fruit"])
```

However... this results in many log lines having the *wrong* value for the resource attribute.

I turned on debug logging for the OTel Collector and (after making three requests to the app) I see this:

```
2025-07-04T20:50:54.423Z	info	Logs	{"resource": {"service.instance.id": "f32d9e62-9cc1-4ab6-b48b-7814eca4490f", "service.name": "otelcol-contrib", "service.version": "0.129.0"}, "otelcol.component.id": "debug/logs", "otelcol.component.kind": "exporter", "otelcol.signal": "logs", "resource logs": 1, "log records": 3}
2025-07-04T20:50:54.425Z	info	ResourceLog #0
Resource SchemaURL: 
Resource attributes:
     -> service.name: Str(from_envar)
     -> process.pid: Int(49856)
     -> process.command: Str(bin/rails)
     -> process.runtime.name: Str(ruby)
     -> process.runtime.version: Str(3.2.2)
     -> process.runtime.description: Str(ruby 3.2.2 (2023-03-30 revision e51014f9c0) [arm64-darwin22])
     -> telemetry.sdk.name: Str(opentelemetry)
     -> telemetry.sdk.language: Str(ruby)
     -> telemetry.sdk.version: Str(1.8.0)
     -> deployment.environment: Str(development)
     -> k8s.namespace.name: Str()
     -> fruit: Str(peach)
ScopeLogs #0
ScopeLogs SchemaURL: 
InstrumentationScope rails_otel_demo 1.0.0
LogRecord #0
ObservedTimestamp: 2025-07-04 20:50:53.730338 +0000 UTC
Timestamp: 2025-07-04 20:50:53.730332 +0000 UTC
SeverityText: INFO
SeverityNumber: Unspecified(0)
Body: Str(Fagus grandifolia)
Attributes:
     -> acorns: Bool(false)
     -> foo: Str(bar)
     -> customer_id: Int(12345)
     -> fruit: Str(apple)
     -> abcdefg: Str(20250704-1413)
Trace ID: d38f4896efffff519ad5fe883ec048d4
Span ID: 90c5c7209b69ec06
Flags: 1
LogRecord #1
ObservedTimestamp: 2025-07-04 20:50:53.760268 +0000 UTC
Timestamp: 2025-07-04 20:50:53.760267 +0000 UTC
SeverityText: INFO
SeverityNumber: Unspecified(0)
Body: Str(Fagus grandifolia)
Attributes:
     -> acorns: Bool(false)
     -> foo: Str(bar)
     -> customer_id: Int(12345)
     -> fruit: Str(apple)
     -> abcdefg: Str(20250704-1413)
Trace ID: 3406a8ca42f029eefad1a516b0c71cbc
Span ID: 7c621ba598199805
Flags: 1
LogRecord #2
ObservedTimestamp: 2025-07-04 20:50:53.761071 +0000 UTC
Timestamp: 2025-07-04 20:50:53.76107 +0000 UTC
SeverityText: INFO
SeverityNumber: Unspecified(0)
Body: Str(Fagus grandifolia)
Attributes:
     -> acorns: Bool(false)
     -> foo: Str(bar)
     -> customer_id: Int(12345)
     -> fruit: Str(peach)
     -> abcdefg: Str(20250704-1413)
Trace ID: 8aa2a8366b04de6b6d0c34e59ed626c4
Span ID: 8bf183d21067fd87
Flags: 1
	{"resource": {"service.instance.id": "f32d9e62-9cc1-4ab6-b48b-7814eca4490f", "service.name": "otelcol-contrib", "service.version": "0.129.0"}, "otelcol.component.id": "debug/logs", "otelcol.component.kind": "exporter", "otelcol.signal": "logs"}
```

The processor is working on each log record, and the last one wins as far as setting the resource attribute.

### Questions

1. How is this related to the batching in the OTel Ruby SDK which uses a BatchLogRecordProcessor by default, and/or the batch processor in the OTel Collector itself? I see that there is one `ResourceLog` with three `LogRecord`s here.

### Further Debugging

Sending 300 requests to the application results in logs from the OTel Ruby SDK saying:

```
D, [2025-07-06T08:19:34.226049 #55700] DEBUG -- : Successfully exported 73 log records
D, [2025-07-06T08:19:35.238706 #55700] DEBUG -- : Successfully exported 227 log records
```

and then debug logs from the OTel Collector show:

```
2025-07-06T12:19:34.233Z	info	Logs	{"resource": {"service.instance.id": "5b1544e8-89cb-483a-be58-1e7bbef8b6f4", "service.name": "otelcol-contrib", "service.version": "0.129.0"}, "otelcol.component.id": "debug/logs", "otelcol.component.kind": "exporter", "otelcol.signal": "logs", "resource logs": 4, "log records": 73}
...
2025-07-06T12:19:35.244Z	info	Logs	{"resource": {"service.instance.id": "5b1544e8-89cb-483a-be58-1e7bbef8b6f4", "service.name": "otelcol-contrib", "service.version": "0.129.0"}, "otelcol.component.id": "debug/logs", "otelcol.component.kind": "exporter", "otelcol.signal": "logs", "resource logs": 4, "log records": 227}
...
```

So we can see that the batch (?) of log records from the OTel SDK is still kept together  when it is sent to the debug/logs exporter, but it is split up into multiple resource logs.

## Solution

Use the Group By Attributes processor processor instead.

https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/groupbyattrsprocessor

```
processors:
  batch: {}
  groupbyattrs:
    keys:
      - fruit
```

Be sure to also include it in the pipeline:
```
service:
  pipelines:
    logs:
      ...
      processors: [groupbyattrs, batch]
```

Then the result of sending three logs with `fruit` and `original_fruit` attributes set to either apple or peach is the following:

```
2025-07-05T00:01:06.261Z	info	Logs	{"resource": {"service.instance.id": "fca81eb0-98e1-478d-9925-6b49f940f529", "service.name": "otelcol-contrib", "service.version": "0.129.0"}, "otelcol.component.id": "debug/logs", "otelcol.component.kind": "exporter", "otelcol.signal": "logs", "resource logs": 2, "log records": 3}
2025-07-05T00:01:06.262Z	info	ResourceLog #0
Resource SchemaURL: 
Resource attributes:
     -> service.name: Str(from_envar)
     -> process.pid: Int(43554)
     -> process.command: Str(bin/rails)
     -> process.runtime.name: Str(ruby)
     -> process.runtime.version: Str(3.2.2)
     -> process.runtime.description: Str(ruby 3.2.2 (2023-03-30 revision e51014f9c0) [arm64-darwin22])
     -> telemetry.sdk.name: Str(opentelemetry)
     -> telemetry.sdk.language: Str(ruby)
     -> telemetry.sdk.version: Str(1.8.0)
     -> deployment.environment: Str(development)
     -> k8s.namespace.name: Str()
     -> fruit: Str(peach)
ScopeLogs #0
ScopeLogs SchemaURL: 
InstrumentationScope rails_otel_demo 1.0.0
LogRecord #0
ObservedTimestamp: 2025-07-05 00:01:05.408132 +0000 UTC
Timestamp: 2025-07-05 00:01:05.40813 +0000 UTC
SeverityText: INFO
SeverityNumber: Unspecified(0)
Body: Str(Some log message)
Attributes:
     -> acorns: Bool(true)
     -> foo: Str(bar)
     -> customer_id: Int(6917)
     -> original_fruit: Str(peach)
     -> abcdefg: Str(20250704-1956)
Trace ID: 
Span ID: 
Flags: 0
ResourceLog #1
Resource SchemaURL: 
Resource attributes:
     -> service.name: Str(from_envar)
     -> process.pid: Int(43554)
     -> process.command: Str(bin/rails)
     -> process.runtime.name: Str(ruby)
     -> process.runtime.version: Str(3.2.2)
     -> process.runtime.description: Str(ruby 3.2.2 (2023-03-30 revision e51014f9c0) [arm64-darwin22])
     -> telemetry.sdk.name: Str(opentelemetry)
     -> telemetry.sdk.language: Str(ruby)
     -> telemetry.sdk.version: Str(1.8.0)
     -> deployment.environment: Str(development)
     -> k8s.namespace.name: Str()
     -> fruit: Str(apple)
ScopeLogs #0
ScopeLogs SchemaURL: 
InstrumentationScope rails_otel_demo 1.0.0
LogRecord #0
ObservedTimestamp: 2025-07-05 00:01:05.440402 +0000 UTC
Timestamp: 2025-07-05 00:01:05.440401 +0000 UTC
SeverityText: INFO
SeverityNumber: Unspecified(0)
Body: Str(Some log message)
Attributes:
     -> acorns: Bool(true)
     -> foo: Str(bar)
     -> customer_id: Int(9364)
     -> original_fruit: Str(apple)
     -> abcdefg: Str(20250704-1956)
Trace ID: 
Span ID: 
Flags: 0
LogRecord #1
ObservedTimestamp: 2025-07-05 00:01:05.440615 +0000 UTC
Timestamp: 2025-07-05 00:01:05.440615 +0000 UTC
SeverityText: INFO
SeverityNumber: Unspecified(0)
Body: Str(Some log message)
Attributes:
     -> acorns: Bool(true)
     -> foo: Str(bar)
     -> customer_id: Int(9170)
     -> original_fruit: Str(apple)
     -> abcdefg: Str(20250704-1956)
Trace ID: 
Span ID: 
Flags: 0
	{"resource": {"service.instance.id": "fca81eb0-98e1-478d-9925-6b49f940f529", "service.name": "otelcol-contrib", "service.version": "0.129.0"}, "otelcol.component.id": "debug/logs", "otelcol.component.kind": "exporter", "otelcol.signal": "logs"}
```

Now the batch is split into two `ResourceLog`s based on the value of the fruit attribute, which has been removed from the `LogRecord`s and moved up to a Resource Attribute.

To verify that it's working reformat the log line in Loki with:
```
{deployment_environment="development"} | line_format `{{if ne .fruit .original_fruit}}BAD{{else}}OK {{end}} {{.fruit}} {{.original_fruit}}
```