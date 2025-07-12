
### Configuring Logging

In the opentelemetry.rb config file in a Rails app:
```
# Configure OpenTelemetry SDK internal logging to file
otel_log_file = Rails.root.join('log', 'opentelemetry_sdk.log')
OpenTelemetry.logger = Logger.new(otel_log_file, 'daily')
OpenTelemetry.logger.level = Logger::DEBUG
```
Result
```
rails-otel-demo $ ls log
development.log			opentelemetry_sdk.log.20250703
opentelemetry_sdk.log		opentelemetry_sdk.log.20250704
opentelemetry_sdk.log.20250702	opentelemetry_sdk.log.20250705
```

## 2025-02-25

opentelemetry-logs-sdk 0.2.0 and opentelemetry-logs-api 0.2.0 were released 2025-02-25 in Development status

## 2024-09

As of Sept 2024 the OpenTelemetry Ruby SDK is not finished and cannot be used for logging.

- https://www.perplexity.ai/search/where-is-the-community-for-the-l4fTtVBsSROOGSF4tiwgMA
- https://www.rubydoc.info/gems/opentelemetry-sdk#how-can-i-get-involved
- https://github.com/open-telemetry/opentelemetry-ruby/discussions
- https://github.com/open-telemetry/community#community-meetings
- most recent Ruby SIG meeting https://zoom.us/rec/share/hbSGXlA6lC2_NBKhca04gb-ih4BYAaYufPYIn0H65Kedjh9IZzkRBxrA5hBX-CzB.cWB9nRUnUgYR8fhb