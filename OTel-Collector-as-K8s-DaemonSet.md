### Ruby SDK Configuration
Make sure your Ruby app sends to the collector using the node IP (not localhost in this case):
```
ENV['OTEL_EXPORTER_OTLP_ENDPOINT'] = "http://#{ENV['NODE_IP']}:4318"
```