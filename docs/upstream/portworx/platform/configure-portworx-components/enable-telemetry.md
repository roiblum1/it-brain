# Portworx Telemetry

Source: https://docs.portworx.com/portworx-enterprise/platform/configure-portworx-components/enable-telemetry (Portworx Enterprise latest)

Portworx Telemetry | Portworx Enterprise Documentation

Portworx telemetry provides insights into cluster health, resource utilization, and configuration patterns. Pure 1 uses this data to recommend best practices and improvements tailored to your environment, enabling better resource planning and performance tuning.

This topic describes how to enable Portworx telemetry for Pure1 integration and how to configure the metrics collector. It also explains how to disable telemetry on your cluster.

## Enable Telemetry for Pure1 Integration​

Telemetry to Pure1 is enabled by default when you generate the StorageCluster spec from Portworx Central, unless you disable it by setting `spec.monitoring.telemetry.enabled` to `false`.

With telemetry enabled, Portworx automatically enable telemetry for stork which include Stork logs to be collected and uploaded to Pure1 telemetry. These logs will assist in troubleshooting and observability of Stork operations. For more information, see Stork telemetry.

If telemetry is enabled and the `PX_HTTPS_PROXY` environment variable is set, Portworx disables telemetry and creates a Kubernetes event of type `Warning` to notify you.

If you disabled telemetry during installation, you can enable it by setting `spec.monitoring.telemetry.enabled` to `true` in your StorageCluster spec:

StorageCluster

```

spec:

  monitoring:

    telemetry:

      enabled: true

```

important

Enabling or disabling telemetry on an existing cluster triggers a rolling restart of the Portworx pods for the change to take effect. Portworx by Everpure recommends that you schedule this change during a maintenance window to reduce the risk of service disruption.

If call home is enabled but telemetry is disabled, the Portworx Operator automatically enables telemetry and restarts the Portworx pods. To avoid this automatic change and the associated restart, explicitly set `spec.monitoring.telemetry.enabled` to `true` in the `StorageCluster` specification.

After you enable Pure1 integration:

- Portworx automatically uploads the diagnostics bundle and real-time Prometheus metrics from your Portworx cluster to Pure1. If you are running Portworx Operator version 25.5.2 or later, you can disable uploading real-time Prometheus metrics to Pure1 by disabling the metrics collector while keeping telemetry enabled. For more information, see Metrics collector configuration.

- You can use Pure1 AI Copilot to interact with your Portworx storage clusters using natural language. For more information, see Portworx on Pure1 AI Copilot.

note

If you are running Operator version 25.5.2 and later with telemetry enabled and you use GitOps to manage your `StorageCluster`, set `metricsCollector.enabled` to `true` in your Git manifest to keep the repository in sync with the cluster state. This is because applying a StorageCluster spec with only `telemetry.enabled: true` automatically sets `metricsCollector.enabled` to `true`.

StorageCluster

```

...

spec:

  monitoring:

    telemetry:

      enabled: true

      metricsCollector:

        enabled: true

```

...

### Additional configuration for air-gapped clusters​

In air-gapped clusters, telemetry is supported via a simple or traditional proxy that serves in HTTP mode. Along with the configuration in the above section, you need to make additional configuration to enable telemetry for air-gapped clusters. If you have a next generation firewall acting as a proxy, or if you have problems with the telemetry configuration, contact Portworx Support for assistance.

To enable telemetry, configure a proxy and add it to the `PX_HTTP_PROXY` or `PX_HTTPS_PROXY` environment variable in your `StorageCluster` specification. Telemetry communicates through the specified proxy.

StorageCluster

```

...

spec:

  env:

    - name: PX_HTTP_PROXY

      value: "http://<IP:port>"

    - name: PX_HTTPS_PROXY

      value: "http://<IP:port>"

...

```

## Metrics collector configuration​

Starting with Portworx Operator 25.5.2, you can configure the metrics collector separately from other telemetry components.

The metrics collector requires telemetry to be enabled. When telemetry is enabled, the metrics collector is enabled by default. You can disable the metrics collector while keeping telemetry enabled, but you cannot enable the metrics collector without telemetry.

When telemetry is enabled, the Operator automatically adds `metricsCollector.enabled: true` to your StorageCluster spec. If you use GitOps to manage your StorageCluster, ensure your Git manifest includes this field so that your Git repository matches the actual cluster state.

The telemetry metrics collector scrapes Prometheus metrics from Portworx pods, forwards these real-time metrics to Pure1 for monitoring and analytics, and provides data for Pure1 dashboards showing capacity, utilization, and performance trends.

When you disable the metrics collector, real-time metrics forwarding to Pure1 stops, which means Pure1 dashboards no longer display current metrics. However, diagnostics upload to Pure1 continues to work, and support functionality remains intact. Pure1 AI Copilot continues to function because it uses diagnostics data. Your own Prometheus monitoring solutions continue to work normally because Portworx continues exporting metrics locally.

Disable metrics collector while keeping telemetry enabled:

```

spec:

  monitoring:

    telemetry:

      enabled: true

      metricsCollector:

        enabled: false

```

This configuration disables real-time metrics forwarding to Pure1 but maintains diagnostics uploads for support purposes.

Use a custom image for the metrics collector:

```

spec:

  monitoring:

    telemetry:

      enabled: true

      metricsCollector:

        enabled: true

        image: "portworx/realtime-metrics:<version>"

```

This configuration allows you to deploy a specific version or hotfix image for the metrics collector.

## Disable Telemetry​

To disable the metrics collector and telemetry integration, add the following section in your StorageCluster spec:

StorageCluster CRD

```

...

spec:

  monitoring:

    telemetry:

      enabled: false

...

```

This removes the `telemetry` container from the Portworx pod.

important

If you want to disable only the metrics collector while keeping telemetry active for diagnostics upload, refer to the Metrics collector configuration section for more information.

In this topic:
