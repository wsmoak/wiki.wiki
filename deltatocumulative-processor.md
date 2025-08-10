The delta to cumulative processor (deltatocumulativeprocessor) converts metrics from delta temporality to cumulative, by accumulating samples in memory.

https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/deltatocumulativeprocessor

`echo "test.metric:1|c" | nc -u -w1 127.0.0.1 8125`

Add the `statsd` receiver to the OTel Collector config.  

```
receivers:
  statsd:
    endpoint: 0.0.0.0:8125
    transport: udp
    aggregation_interval: 60s
    enable_metric_type: true
    is_monotonic_counter: true
    timer_histogram_mapping:
      - statsd_type: "timing"
        observer_type: "histogram"
```

Send it to the `debug` exporter.

```
exporters:
  debug/metrics:
    verbosity: detailed
...
service:
  pipelines:
    metrics:
      receivers: [statsd]
      exporters: [debug/metrics]
```

Example:
```
2025-08-09T10:40:45.087Z        info    ResourceMetrics #0
Resource SchemaURL: 
ScopeMetrics #0
ScopeMetrics SchemaURL: 
InstrumentationScope github.com/open-telemetry/opentelemetry-collector-contrib/receiver/statsdreceiver 0.131.1
Metric #0
Descriptor:
     -> Name: rails_otel_demo.another.thing
     -> Description: 
     -> Unit: 
     -> DataType: Sum
     -> IsMonotonic: true
     -> AggregationTemporality: Delta
NumberDataPoints #0
Data point attributes:
     -> metric_type: Str(counter)
StartTimestamp: 2025-08-09 10:39:45.079835388 +0000 UTC
Timestamp: 2025-08-09 10:40:45.079139263 +0000 UTC
Value: 1
```

Add the `deltatocumulative` processor in the OTel Collector pipeline.

```
    metrics:
      receivers: [statsd]
      processors: [deltatocumulative]
      exporters: [debug/metrics]
```

Example:

```
ScopeMetrics #5
ScopeMetrics SchemaURL: 
InstrumentationScope github.com/open-telemetry/opentelemetry-collector-contrib/receiver/statsdreceiver 0.131.1
Metric #0
Descriptor:
     -> Name: rails_otel_demo.incredible.thing
     -> Description: 
     -> Unit: 
     -> DataType: Sum
     -> IsMonotonic: true
     -> AggregationTemporality: Cumulative
NumberDataPoints #0
Data point attributes:
     -> metric_type: Str(counter)
StartTimestamp: 2025-08-09 10:56:24.678030087 +0000 UTC
Timestamp: 2025-08-09 10:57:24.678513378 +0000 UTC
Value: 4
```

Back to: [[OTel Collector]]