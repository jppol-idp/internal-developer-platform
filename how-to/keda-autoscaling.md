---
title: KEDA Autoscaling
nav_order: 20
parent: How to...
domain: public
layout: last-reviewed
last_reviewed_on: 2026-12-11
review_in: 6 months
---

# KEDA Autoscaling

## Background

KEDA (Kubernetes Event Driven Autoscaler) enables pod-level autoscaling based on custom metrics, complementing our existing Karpenter node-level scaling.

On our clusters, the standard Kubernetes HPA (Horizontal Pod Autoscaler) can only scale on CPU and memory, since no custom metrics adapter is installed. KEDA extends this with:

- **Custom Prometheus metrics**: Scale based on any metric in your monitoring stack
- **Scale-to-zero**: Reduce costs by scaling idle workloads to zero replicas
- **Event-driven scaling**: React to queue lengths, request rates, or custom application metrics

This is particularly useful for:
- GPU workloads that should scale based on inference queue length
- Batch processing jobs that scale with pending work
- Cost optimization by scaling down unused resources

## Important Limitations

{: .warning }
> **KEDA is currently NOT supported by `idp-advanced`**. You can only use KEDA with your own managed Helm charts where you define the ScaledObject resources yourself.
>
> Do not point a ScaledObject at a Deployment created by `idp-advanced`. With `autoscaling.enabled: false` the chart sets a fixed `replicas` count that ArgoCD restores on every sync, and with `autoscaling.enabled: true` the chart creates its own HPA that competes with the one KEDA creates.

{: .warning }
> **Scale-to-zero does not wake up on incoming requests.** With a Prometheus trigger, KEDA only scales up from zero once the metric rises above `activationThreshold`. HTTP requests that arrive while the workload has zero pods fail. Only use `minReplicaCount: 0` for workloads that are not serving traffic directly, such as queue consumers and batch workers.

## How It Works

1. **Define a ScaledObject** that references your Deployment and specifies scaling triggers
2. **KEDA queries your metrics source** (e.g., Prometheus) at regular intervals
3. **KEDA creates and manages an HPA** based on the ScaledObject configuration
4. **Pods scale up/down** based on the metric values and thresholds you define

## Basic Example

Here's a simple ScaledObject that scales a deployment based on a Prometheus metric:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: my-app-scaler
  namespace: my-namespace
spec:
  scaleTargetRef:
    name: my-deployment          # Name of the Deployment to scale
  minReplicaCount: 0             # Enable scale-to-zero
  maxReplicaCount: 10
  cooldownPeriod: 60             # Seconds to wait before scaling down
  pollingInterval: 15            # How often to check metrics
  triggers:
  - type: prometheus
    metadata:
      serverAddress: http://kube-prometheus-stack-prometheus.monitoring:9090
      query: sum(my_app_queue_length{namespace="my-namespace"})
      threshold: "5"             # Target value per replica, see Scaling Behavior
```

## Prometheus Configuration

{: .note }
> KEDA does not auto-discover Prometheus. You must specify the server address in each ScaledObject.

Use this Prometheus URL in your ScaledObjects:
```
http://kube-prometheus-stack-prometheus.monitoring:9090
```

## Scaling Behavior

The number of replicas is calculated as:

```
replicas = ceil(metric_value / threshold)
```

For example, with `threshold: "5"`:
- Metric value 0 → 0 replicas (if minReplicaCount is 0)
- Metric value 4 → 1 replica
- Metric value 12 → 3 replicas
- Metric value 50 → 10 replicas (capped at maxReplicaCount)

## GPU Workload Example

For AI/ML workloads with GPU, you might scale based on inference queue length:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: inference-scaler
  namespace: ai-prod
spec:
  scaleTargetRef:
    name: inference-server
  minReplicaCount: 0
  maxReplicaCount: 5
  cooldownPeriod: 300            # 5 min cooldown for expensive GPU pods
  triggers:
  - type: prometheus
    metadata:
      serverAddress: http://kube-prometheus-stack-prometheus.monitoring:9090
      query: sum(inference_queue_pending_requests{namespace="ai-prod"})
      threshold: "10"
```

## Available Triggers

KEDA supports many trigger types beyond Prometheus:

| Trigger | Use Case |
|---------|----------|
| prometheus | Scale on any Prometheus metric |
| kafka | Scale based on Kafka consumer lag |
| cron | Scheduled scaling |
| cpu/memory | Standard resource metrics |

See [KEDA Scalers Documentation](https://keda.sh/docs/latest/scalers/) for the full list.

{: .note }
> Triggers that read from AWS, such as `aws-sqs-queue`, need AWS credentials for KEDA, which are not set up on the platform. Contact us if you need one of them.

## Troubleshooting

### Check ScaledObject status in ArgoCD

Open your application in ArgoCD and look for the ScaledObject resource. A healthy ScaledObject shows a green status.

You can also check the HPA that KEDA creates automatically - it will be named `keda-hpa-<scaledobject-name>`.

### Check KEDA logs in Grafana

In Grafana, go to the Explore view and query Loki for KEDA operator logs:

```
{namespace="keda", app="keda-operator"}
```

KEDA only logs when it activates or deactivates your workload, i.e. scales from zero up to `minReplicaCount` (or 1) and back down to zero:
```json
{"level":"info","logger":"scaleexecutor","msg":"Successfully updated ScaleTarget","Original Replicas Count":0,"New Replicas Count":1}
{"level":"info","logger":"scaleexecutor","msg":"Successfully set ScaleTarget replicas count to ScaledObject minReplicaCount","Original Replicas Count":1,"New Replicas Count":0}
```

Scaling between 1 and `maxReplicaCount` is done by the HPA, not by KEDA itself, so it does not appear in the KEDA logs. Look at the events on the `keda-hpa-<scaledobject-name>` HPA instead.

### Common issues

**ScaledObject shows error status in ArgoCD**
- Verify Prometheus URL is correct
- Check that your PromQL query is valid in Grafana
- Ensure the metric exists in Prometheus

**Pods not scaling to zero**
- Verify `minReplicaCount: 0` is set
- KEDA waits `cooldownPeriod` seconds (default 300) after the trigger was last active before scaling to zero
- Ensure the metric value is at or below `activationThreshold` (default 0). The workload stays active as long as the metric is above it

**HPA conflict**
- Don't create both a ScaledObject and manual HPA for the same Deployment
- KEDA manages the HPA automatically
- Don't set a fixed `replicas` in your own Deployment manifest, or ArgoCD will reset the replica count on every sync

## Additional Information

- [KEDA Documentation](https://keda.sh/docs/latest/)
- [KEDA Prometheus Scaler](https://keda.sh/docs/latest/scalers/prometheus/)

For questions or issues, contact the platform team via:
- **Slack**: Your team's IDP Slack channel
