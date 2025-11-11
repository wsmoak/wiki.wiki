How it works with DaemonSet: 

The k8s attributes processor
1. Extracts the pod IP from incoming telemetry data (from the connection metadata)
2. Queries the Kubernetes API to look up pod details using that IP
3. Enriches the telemetry with k8s attributes like namespace, pod name, labels, etc.

Key Configuration Requirements
1. RBAC Permissions
Your collector needs permissions to query the K8s API:

Important Notes

Connection source: The processor needs to identify which pod sent the telemetry. With DaemonSet + hostPort, it uses the connection source IP
Pod IP preservation: Make sure your network setup preserves the original pod IP (usually automatic with hostPort)
Cache: The k8s processor maintains an internal cache of pod metadata to reduce API calls

The official OpenTelemetry Collector Helm chart handles all of this automatically when you deploy in DaemonSet mode: