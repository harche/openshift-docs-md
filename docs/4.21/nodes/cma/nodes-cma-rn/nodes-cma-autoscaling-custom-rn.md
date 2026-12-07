You can review the following release notes to learn about changes in the Custom Metrics Autoscaler Operator version 2.20.2. The release notes for the Custom Metrics Autoscaler Operator for Red Hat OpenShift describe new features and enhancements, deprecated features, and known issues.

The Custom Metrics Autoscaler Operator uses the Kubernetes-based Event Driven Autoscaler (KEDA) and is built on top of the OpenShift Container Platform horizontal pod autoscaler (HPA).

> [!NOTE]
> The Custom Metrics Autoscaler Operator for Red Hat OpenShift is provided as an installable component, with a distinct release cycle from the core OpenShift Container Platform. The [Red Hat OpenShift Container Platform Life Cycle Policy](https://access.redhat.com/support/policy/updates/openshift#cma) outlines release compatibility.

# Supported versions

The following table defines the Custom Metrics Autoscaler Operator versions for each OpenShift Container Platform version.

| Version | OpenShift Container Platform version | General availability |
|---------|--------------------------------------|----------------------|
| 2.20.2  | 4.22                                 | General availability |
| 2.20.2  | 4.21                                 | General availability |
| 2.20.2  | 4.20                                 | General availability |
| 2.20.2  | 4.19                                 | General availability |
| 2.20.2  | 4.18                                 | General availability |
| 2.20.2  | 4.17                                 | General availability |
| 2.20.2  | 4.16                                 | General availability |
| 2.20.2  | 4.15                                 | General availability |
| 2.20.2  | 4.14                                 | General availability |
| 2.20.2  | 4.13                                 | General availability |
| 2.20.2  | 4.12                                 | General availability |

# Custom Metrics Autoscaler Operator 2.20.2 release notes

Issued: 03 December 2026

You can review the following release notes to learn about the new features provided in this release of the Custom Metrics Autoscaler Operator.

The following advisory is available for the Custom Metrics Autoscaler Operator:

- [RHBA-2026:108010](https://access.redhat.com/errata/RHBA-2026:108010)

> [!IMPORTANT]
> Before installing this version of the Custom Metrics Autoscaler Operator, remove any previously installed Technology Preview versions or the community-supported version of Kubernetes-based Event Driven Autoscaler (KEDA).

New features and enhancements
The following items are new features in this release:

- Configurable replica counts for Custom Metrics Autoscaler components. You can set the replica count for the Custom Metrics Autoscaler components, the KEDA operator, the metrics server, and the admission webhook, independently in the `KedaController` custom resource. Use the `spec.operator.replicas`, `spec.metricsServer.replicas`, and `spec.admissionWebhooks.replicas` fields. With more than one replica, the component stays available if a pod fails. If you do not set a replica count, the component runs one replica by default.

  The Operator uses leader election, so a second Operator replica serves as a standby. Additional Operator replicas do not increase availability. You can run more than two replicas of the metrics server and the admission webhooks.

  For more information, see [Edit the Keda Controller CR](../../../nodes/cma/nodes-cma-autoscaling-custom-install.xml#nodes-cma-autoscaling-keda-controller-edit_nodes-cma-autoscaling-custom-install).

- Environment variables for Custom Metrics Autoscaler components. You can set environment variables in the `KedaController` custom resource (CR) for the Custom Metrics Autoscaler components: the KEDA operator, the metrics server, and the admission webhook. A value replaces an environment variable of the same name on that component, including a variable set by the Custom Metrics Autoscaler Operator.

  For example, the `KEDA_HTTP_DEFAULT_TIMEOUT` environment variable sets the HTTP client timeout for scalers, in milliseconds. Without this setting, outbound HTTP requests initiated by individual scalers fall back to hard-coded client defaults, which could cause failures in high-latency network environments.

  For the environment variables that change component behavior, see the [KEDA cluster documentation](https://keda.sh/docs/2.20/operate/cluster/).

  For more information on editing the `KedaController` CR, see [Edit the Keda Controller CR](../../../nodes/cma/nodes-cma-autoscaling-custom-install.xml#nodes-cma-autoscaling-keda-controller-edit_nodes-cma-autoscaling-custom-install).

- Support for the HTTP Add-on extension. The Custom Metrics Autoscaler Operator supports the HTTP Add-on extension, which allows you to automatically scale an HTTP-based application by using the number of HTTP requests to that application.

  For more information, see [Scaling applications based on HTTP traffic](../../../nodes/cma/nodes-cma-autoscaling-custom-http-add-on.xml#nodes-cma-autoscaling-custom-http-add-on).
