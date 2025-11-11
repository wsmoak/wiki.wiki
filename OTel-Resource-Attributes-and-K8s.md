You can have the Ruby SDK add the k8s attributes directly using the Kubernetes Downward API to inject pod metadata as environment variables, then use those in your OpenTelemetry configuration.

## Method 1: Using OTEL_RESOURCE_ATTRIBUTES with Downward API
In your deployment/pod spec (values.yaml):

```
yamlenv:
  - name: K8S_NODE_NAME
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName
  - name: K8S_POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: K8S_POD_NAMESPACE
    valueFrom:
      fieldRef:
        fieldPath: metadata.namespace
  - name: K8S_POD_IP
    valueFrom:
      fieldRef:
        fieldPath: status.podIP
  - name: K8S_POD_UID
    valueFrom:
      fieldRef:
        fieldPath: metadata.uid
  - name: K8S_POD_SERVICE_ACCOUNT
    valueFrom:
      fieldRef:
        fieldPath: spec.serviceAccountName
  
  # Combine into OTEL_RESOURCE_ATTRIBUTES
  - name: OTEL_RESOURCE_ATTRIBUTES
    value: "k8s.namespace.name=$(K8S_POD_NAMESPACE),k8s.pod.name=$(K8S_POD_NAME),k8s.pod.uid=$(K8S_POD_UID),k8s.node.name=$(K8S_NODE_NAME),k8s.pod.ip=$(K8S_POD_IP)"
```

The Ruby SDK will automatically pick up OTEL_RESOURCE_ATTRIBUTES and add these to all telemetry.

## Method 2: Using Labels and Annotations
You can also expose pod labels and annotations:

```
yamlenv:
  # Get specific labels
  - name: APP_VERSION
    valueFrom:
      fieldRef:
        fieldPath: metadata.labels['app.kubernetes.io/version']
  - name: APP_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.labels['app.kubernetes.io/name']
  
  # Get annotations
  - name: DEPLOYMENT_VERSION
    valueFrom:
      fieldRef:
        fieldPath: metadata.annotations['deployment.version']
  
  - name: OTEL_RESOURCE_ATTRIBUTES
    value: "k8s.namespace.name=$(K8S_POD_NAMESPACE),k8s.pod.name=$(K8S_POD_NAME),app.version=$(APP_VERSION),app.name=$(APP_NAME)"
```

## Method 3: Programmatic in Ruby
If you need more control, set resources programmatically:

```
rubyrequire 'opentelemetry/sdk'

# Build resource from environment variables
k8s_resource = OpenTelemetry::SDK::Resources::Resource.create(
  'k8s.namespace.name' => ENV['K8S_POD_NAMESPACE'],
  'k8s.pod.name' => ENV['K8S_POD_NAME'],
  'k8s.pod.uid' => ENV['K8S_POD_UID'],
  'k8s.node.name' => ENV['K8S_NODE_NAME'],
  'service.name' => ENV['APP_NAME'] || 'my-service',
  'service.version' => ENV['APP_VERSION'] || 'unknown'
)

OpenTelemetry::SDK.configure do |c|
  c.resource = k8s_resource
  c.use_all # or configure specific instrumentations
end
```

Benefits of this approach:

No extra API calls - The Downward API data is injected at pod creation
No RBAC needed - Doesn't need cluster-wide permissions
Lower collector overhead - Collector doesn't need to look up and cache pod metadata
Consistent attributes - Same k8s attributes across all telemetry from the pod
Works with any collector setup - DaemonSet, sidecar, or service

This is actually the pattern recommended by many Kubernetes-native applications. The collector can then focus on its core job of receiving, processing, and exporting telemetry without needing to enrich it with k8s metadata.