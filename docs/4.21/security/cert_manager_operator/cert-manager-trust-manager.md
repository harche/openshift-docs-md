The trust-manager operand simplifies the distribution of certificate authority (CA) certificates across OpenShift Container Platform clusters. As an administrator, you can configure the operand according to the cluster requirements and manage trust bundles efficiently.

The trust-manager operand provides the following benefits:

- Distribution of CA certificates across your cluster as a Day 2 operation.

- Consolidation of certificates from multiple sources, such as ConfigMaps, Secrets, inline data, and default CAs, into a single trust bundle.

- Automatic updates to target objects whenever the underlying source certificates change.

- Creation of trust bundles as secret objects for applications that explicitly require secrets instead of ConfigMap objects.

- Automatic integration with the default trusted CA bundle of the cluster, requiring no manual configuration.

After you install the `trust-manager` operand, you can configure how the operand filters certificates, where it writes `Bundle` targets, how it issues the validating webhook TLS certificate, how labels and annotations appear on that TLS `Secret` object, how cluster TLS security profiles apply to the webhook, and which network policies the Operator creates for `trust-manager` pods.

# Install the trust-manager operand

You can install the trust-manager operand to enable the automated distribution of trust bundles across your cluster namespaces. The trust-manager operand is not installed by default.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed cert-manager Operator for Red Hat OpenShift.

</div>

<div>

<div class="title">

Procedure

</div>

1.  Enable the trust manager add-on feature in the Operator subscription by running the following command:

    ``` terminal
    oc -n cert-manager-operator patch subscription cert-manager-operator \
      --type='merge' \
      -p '{"spec":{"config":{"env":[{"name":"UNSUPPORTED_ADDON_FEATURES","value":"TrustManager=true"}]}}}'
    ```

2.  Create a YAML file, for example, `trust-manager.yaml`, that defines the `TrustManager` custom resource (CR) as shown in the following example:

    <div class="formalpara">

    <div class="title">

    Example trust-manager.yaml

    </div>

    ``` yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: TrustManager
    metadata:
      name: cluster
    spec:
      trustManagerConfig:
        logLevel: 2
        logFormat: "text"
        trustNamespace: "cert-manager"
        filterExpiredCertificates: "Enabled"
        secretTargets:
          policy: "Custom"
          authorizedSecrets:
            - "my-trust-bundle"
            - "app-ca-bundle"
        defaultCAPackage:
          policy: "Enabled"
        resources: {}
        affinity: {}
        tolerations: []
        nodeSelector: {}
      controllerConfig:
        labels:
          environment: "production"
          team: "platform"
        annotations:
          example.com/managed-by: "cert-manager-operator"
    ```

    </div>

    > [!NOTE]
    > Because you can create only one instance of `TrustManager` CR per cluster, the `metadata.name` field must be set to `cluster`.

3.  Create the `TrustManager` CR by running the following command:

    ``` terminal
    $ oc create -f trust-manager.yaml
    ```

</div>

<div>

<div class="title">

Verification

</div>

- Verify that the `trust-manager` operand is running successfully by running the following command:

  ``` terminal
  $ oc get TrustManager cluster -o jsonpath='{.status.conditions}' | jq
  ```

  <div class="formalpara">

  <div class="title">

  Example output

  </div>

  ``` terminal
  [
    {
      "lastTransitionTime": "2026-03-27T11:54:50Z",
      "message": "",
      "reason": "Ready",
      "status": "False",
      "type": "Degraded"
    },
    {
      "lastTransitionTime": "2026-03-27T11:54:50Z",
      "message": "reconciliation successful",
      "reason": "Ready",
      "status": "True",
      "type": "Ready"
    }
  ]
  ```

  </div>

  The `message` field in the output must have the value `reconciliation successful`.

- Verify that the `trust-manager` deployment is running successfully in the `cert-manager` namespace:

  ``` terminal
  $ oc get Deployments -l "app.kubernetes.io/name=cert-manager-trust-manager" -n cert-manager
  ```

  <div class="formalpara">

  <div class="title">

  Example output

  </div>

  ``` terminal
  NAME            READY   UP-TO-DATE   AVAILABLE   AGE
  trust-manager   1/1     1            1           109s
  ```

  </div>

- Verify that the status of the pod is `Running` by running the following command:

  ``` terminal
  $ oc get pods -l "app.kubernetes.io/name=cert-manager-trust-manager" -n cert-manager
  ```

  <div class="formalpara">

  <div class="title">

  Example output

  </div>

  ``` terminal
  NAME                             READY   STATUS    RESTARTS   AGE
  trust-manager-547bb59b4b-hd6mv    1/1     Running   0          24s
  ```

  </div>

</div>

<div>

<div class="title">

Next step

</div>

- Configuring trust bundle

</div>

# Configure trust bundle

After installing the trust-manager operand, you must use the Bundle custom resource (CR) to distribute certificate authority (CA) certificates across your cluster. A trust bundle combines certificate sources and maintains target `ConfigMap` and `Secret` objects across selected namespaces.

If you configure your trust bundle to use the default CAs, you do not need to manually provision the source certificates. The controller reads them from the `cert-manager-operator-trusted-ca-bundle` ConfigMap, which is injected by the Cluster Network Operator (CNO) during the Operator installation.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed `trust-manager` operand.

</div>

<div>

<div class="title">

Procedure

</div>

1.  To inject the trust bundle into a specific namespace, apply the required label by running the following command:

    ``` terminal
    $ oc patch namespace <namespace> --type=merge '{"metadata":{"labels":{"trust.cert-manager.io/inject":"true"}}}'
    ```

    The trust-manager operand creates the target bundle in all namespaces that match the label selector defined in your `Bundle` CR.

2.  Create a YAML file, for example, `bundle.yaml`, that defines the `Bundle` object as shown in the following example:

    ``` yaml
    apiVersion: trust.cert-manager.io/v1alpha1
    kind: Bundle
    metadata:
      name: example-bundle
    spec:
      sources:
        - useDefaultCAs: true
      target:
        configMap:
          key: ca-certificates.crt
        secret:
          key: ca-certificates.crt
        namespaceSelector:
          matchLabels:
            trust.cert-manager.io/inject: "true"
    ```

    For more information on bundle configurations, see [trust-manager usage](https://cert-manager.io/docs/trust/trust-manager/#usage).

    > [!NOTE]
    > If your Bundle CR targets a `Secret` object, you must set the `spec.trustManagerConfig.secretTargets.policy` field in your TrustManager CR to `Custom` and add the name of target secret to the `spec.trustManagerConfig.secretTargets.authorizedSecrets` list. If the `spec.trustManagerConfig.secretTargets.policy` field is set to `Disabled`, the Bundle CR fails to create the target secret.

3.  Create the `Bundle` custom resource by running the following command:

    ``` terminal
    $ oc create -f bundle.yaml
    ```

</div>

<div>

<div class="title">

Verification

</div>

- Verify the status of Bundle CR by running the following command:

  ``` terminal
  $ oc get Bundle example-bundle -o jsonpath='{.status.conditions}' | jq
  ```

  In the output, the `reason` must be set to `Synced` and `status` must be set to `True`, as shown in the following example:

  ``` terminal
  [
    {
      "lastTransitionTime": "2026-03-27T12:03:42Z",
      "message": "Successfully synced Bundle to namespaces that match this label selector: trust.cert-manager.io/inject=true",
      "observedGeneration": 1,
      "reason": "Synced",
      "status": "True",
      "type": "Synced"
    }
  ]
  ```

- Verify the target secret by running the following command:

  ``` terminal
  $ oc describe secret example-bundle -n trust-bundle-target
  ```

  <div class="formalpara">

  <div class="title">

  Example output

  </div>

  ``` terminal
  Name:         example-bundle
  Namespace:    trust-bundle-target
  Labels:       trust.cert-manager.io/bundle=example-bundle
  Annotations:  trust.cert-manager.io/hash: 55c00f8109c4c6b1ee4710aa53ad280355973f25444d6bb13a93851af0d8f5d8

  Type:  Opaque

  Data
  ====
  ca-certificates.crt:  219257 bytes
  ```

  </div>

- Verify the target ConfigMap by running the following command:

  ``` terminal
  $ oc get cm example-bundle -n trust-bundle-target
  ```

  <div class="formalpara">

  <div class="title">

  Example output

  </div>

  ``` terminal
  NAME             DATA   AGE
  example-bundle   1      4m25s
  ```

  </div>

</div>

# Restricting Bundle target namespaces

You can limit the namespaces in which the `trust-manager` operand writes `Bundle` targets so that certificates are distributed only to approved namespaces.

If you do not set a list, `trust-manager` writes targets in all namespaces that match the `Bundle` `namespaceSelector` field, which is the default behavior.

When you set `spec.trustManagerConfig.targetNamespaces`, `trust-manager` writes `Bundle` targets only in the listed namespaces. Trust sources continue to be read from `spec.trustManagerConfig.trustNamespace`. Namespaces that do not exist yet, or that are terminating, are skipped until they become active. The `TrustManager` CR can still report `Ready` while some listed namespaces are pending.

> [!NOTE]
> Removing a namespace from `targetNamespaces` does not delete existing target `ConfigMap` or `Secret` objects in that namespace. You must delete those objects manually if you no longer need them.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed the cert-manager Operator for Red Hat OpenShift.

- You have enabled the `TrustManager` add-on and created the `TrustManager` custom resource (CR) named `cluster`. For more information, see "Install the trust-manager operand".

- The namespaces that you want to list already exist, or you accept that missing namespaces are skipped until they are created.

</div>

<div>

<div class="title">

Procedure

</div>

1.  Edit the `TrustManager` CR by running the following command:

    ``` terminal
    $ oc edit trustmanagers.operator.openshift.io cluster
    ```

2.  Configure the `spec.trustManagerConfig.targetNamespaces` field, as shown in the following example:

    ``` yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: TrustManager
    metadata:
      name: cluster
    spec:
      trustManagerConfig:
        targetNamespaces:
        - app-frontend
        - app-backend
    # ...
    ```

    After the changes are applied, the cert-manager Operator for Red Hat OpenShift updates the `trust-manager` operand so that `Bundle` targets are written only in the listed namespaces.

</div>

<div>

<div class="title">

Verification

</div>

1.  Confirm that the operand is `Ready` by running the following command:

    ``` terminal
    $ oc get trustmanager cluster -o jsonpath='{.status.conditions[?(@.type=="Ready")]}' | jq
    ```

2.  Create or update a `Bundle` object whose `namespaceSelector` matches both an allowed namespace and a namespace that is not listed in `targetNamespaces`. Verify that the target object appears only in the allowed namespace.

</div>

# Filter non-CA certificates from trust bundles

By default, the `trust-manager` operand includes only certificates that have the X.509 `basicConstraints` CA bit set when it builds trust bundles. You can configure the operand to include non-CA certificates.

| Value | Behavior |
|----|----|
| `Enabled` (default) | Only certificates with the CA bit set are included in bundles. |
| `Disabled` | Non-CA certificates are also included in bundles. |

Values for `filterNonCACerts`

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed the cert-manager Operator for Red Hat OpenShift.

- You have enabled the `TrustManager` add-on and created the `TrustManager` custom resource (CR) named `cluster`. For more information, see [Install the trust-manager operand](../../security/cert_manager_operator/cert-manager-trust-manager.xml#cert-manager-trust-manager-install_cert-manager-trust-manager).

</div>

<div>

<div class="title">

Procedure

</div>

1.  Edit the `TrustManager` CR by running the following command:

    ``` terminal
    $ oc edit trustmanagers.operator.openshift.io cluster
    ```

2.  Set `spec.trustManagerConfig.filterNonCACerts`. The following example keeps the default filtering behavior:

    ``` yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: TrustManager
    metadata:
      name: cluster
    spec:
      trustManagerConfig:
        filterNonCACerts: Enabled
    # ...
    ```

    To include non-CA certificates in bundles, set the field to `Disabled`.

</div>

<div>

<div class="title">

Verification

</div>

- Confirm that the `trust-manager` deployment includes the matching argument when the policy is `Enabled` by running the following command:

  ``` terminal
  $ oc -n cert-manager get deploy trust-manager -o jsonpath='{.spec.template.spec.containers[0].args}' | jq
  ```

  The output includes `--filter-non-ca-certs=true` when `filterNonCACerts` is `Enabled`.

</div>

# Configuring the trust-manager webhook TLS certificate

You can configure the cert-manager `Certificate` object that issues the serving TLS material for the `trust-manager` validating webhook. You can adjust the certificate settings and the resources that the Operator creates to support it.

The cert-manager Operator for Red Hat OpenShift creates a cert-manager `Certificate` object named `trust-manager` in the `cert-manager` namespace. That certificate issues the serving TLS material stored in the `trust-manager-tls` `Secret` object for the `trust-manager` validating webhook.

You can configure the webhook certificate by using `spec.trustManagerConfig.webhookTLS`:

- `certManager` controls duration, renew-before, private key settings, signature algorithm, and the issuer reference.

- `approverPolicy.bootstrapResources` controls whether the Operator creates a `CertificateRequestPolicy` object and related RBAC so that cert-manager `approver-policy` can approve the webhook `CertificateRequest` object. The default value is `Enabled`.

When `webhookTLS.certManager` is unset, the Operator creates and uses a self-signed `Issuer` object in the `cert-manager` namespace and applies cert-manager defaults for unset certificate fields.

> [!IMPORTANT]
> If you set `approverPolicy.bootstrapResources` to `Enabled`, cert-manager `approver-policy` must be installed. If the `CertificateRequestPolicy` custom resource definition (CRD) is missing while bootstrap is enabled, `TrustManager` reconciliation fails until you install `approver-policy` or set `bootstrapResources` to `Disabled`.

## Configuring certificate duration and private key settings

You can configure the validity period, renewal window, private key settings, and signature algorithm of the webhook TLS certificate.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed the cert-manager Operator for Red Hat OpenShift.

- You have enabled the `TrustManager` add-on and created the `TrustManager` custom resource (CR) named `cluster`. For more information, see [Install the trust-manager operand](../../security/cert_manager_operator/cert-manager-trust-manager.xml#cert-manager-trust-manager-install_cert-manager-trust-manager).

</div>

<div>

<div class="title">

Procedure

</div>

1.  Edit the `TrustManager` CR by running the following command:

    ``` terminal
    $ oc edit trustmanagers.operator.openshift.io cluster
    ```

2.  Configure `spec.trustManagerConfig.webhookTLS.certManager`, as shown in the following example:

    ``` yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: TrustManager
    metadata:
      name: cluster
    spec:
      trustManagerConfig:
        webhookTLS:
          certManager:
            certificateDuration: 8760h
            certificateRenewBefore: 720h
            privateKeyAlgorithm: ECDSA
            privateKeySize: 256
            privateKeyRotationPolicy: Always
            certificateSignatureAlgorithm: ECDSAWithSHA256
          approverPolicy:
            bootstrapResources: Enabled
    # ...
    ```

    where:

    `certificateDuration`
    Optional. Requested validity period of the webhook TLS certificate. The minimum value is `1h`. When unset, cert-manager uses its default duration.

    `certificateRenewBefore`
    Optional. How long before expiry cert-manager renews the certificate. The minimum value is `5m`. The value must be less than `certificateDuration`, or less than `2160h` when `certificateDuration` is unset.

    `privateKeyAlgorithm`
    Optional. Allowed values are `RSA`, `ECDSA`, and `Ed25519`. The default value is `Ed25519`.

    `privateKeySize`
    Optional. For `RSA`, allowed values are `2048`, `4096`, and `8192`. For `ECDSA`, allowed values are `256`, `384`, and `521`. Ignored for `Ed25519`.

    `privateKeyRotationPolicy`
    Optional. Allowed values are `Always` and `Never`. The default value is `Always`.

    `certificateSignatureAlgorithm`
    Optional. Must match the private key algorithm. The default value is `PureEd25519`.

    `approverPolicy.bootstrapResources`
    Optional. Set to `Enabled` to create the webhook `CertificateRequestPolicy` object and related RBAC, or `Disabled` to skip and remove those resources. The default value is `Enabled`.

</div>

<div>

<div class="title">

Verification

</div>

1.  Confirm that the webhook `Certificate` object reflects your settings by running the following command:

    ``` terminal
    $ oc -n cert-manager get certificate trust-manager -o yaml
    ```

2.  Confirm that the `trust-manager-tls` `Secret` object exists and is referenced by the validating webhook configuration.

</div>

## Configuring a custom Issuer or ClusterIssuer for webhook TLS

You can point the webhook `Certificate` object at a different `Issuer` or `ClusterIssuer` object by setting `spec.trustManagerConfig.webhookTLS.certManager.issuerRef`.

When you set a custom issuer reference:

- The Operator does not create the self-signed bootstrap `Issuer` object, and deletes that `Issuer` object if the Operator still manages it.

- When `approverPolicy.bootstrapResources` is `Enabled`, the bootstrapped `CertificateRequestPolicy` selector uses the same issuer.

> [!IMPORTANT]
> The issuer that you reference must store a CA certificate in the `ca.crt` key of the issued `Secret` object. An ACME or other public issuer that leaves `ca.crt` empty prevents `inject-ca-from-secret` from populating the validating webhook `caBundle` field, and webhook admission fails.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed the cert-manager Operator for Red Hat OpenShift.

- You have enabled the `TrustManager` add-on and created the `TrustManager` custom resource (CR) named `cluster`. For more information, see "Install the trust-manager operand".

- You have created an `Issuer` or `ClusterIssuer` object that issues certificates with a CA stored in `ca.crt`.

</div>

<div>

<div class="title">

Procedure

</div>

1.  Edit the `TrustManager` CR by running the following command:

    ``` terminal
    $ oc edit trustmanagers.operator.openshift.io cluster
    ```

2.  Set `spec.trustManagerConfig.webhookTLS.certManager.issuerRef`, as shown in the following example that uses a cluster-scoped issuer:

    ``` yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: TrustManager
    metadata:
      name: cluster
    spec:
      trustManagerConfig:
        webhookTLS:
          certManager:
            issuerRef:
              name: my-webhook-ca
              kind: ClusterIssuer
              group: cert-manager.io
    # ...
    ```

    where:

    `name`
    Required. Name of the issuer.

    `kind`
    Optional. Must be `Issuer` or `ClusterIssuer`. Defaults to `Issuer`.

    `group`
    Optional. Must be `cert-manager.io`. Defaults to `cert-manager.io`.

    If `kind` is `Issuer`, the issuer must exist in the `cert-manager` namespace where the webhook `Certificate` object is created.

    After the changes are applied, the cert-manager Operator for Red Hat OpenShift updates the webhook `Certificate` object to use the referenced issuer and removes the Operator-managed self-signed `Issuer` object when it no longer applies.

</div>

<div>

<div class="title">

Verification

</div>

1.  Confirm that the webhook `Certificate` object references your issuer by running the following command:

    ``` terminal
    $ oc -n cert-manager get certificate trust-manager -o jsonpath='{.spec.issuerRef}' | jq
    ```

2.  Confirm that the `trust-manager-tls` `Secret` object contains `tls.crt`, `tls.key`, and `ca.crt`.

3.  Confirm that the validating webhook configuration has a non-empty `caBundle` field.

</div>

# Propagating labels and annotations to the webhook TLS Secret

You can apply labels and annotations to the resources that the Operator creates for `trust-manager`, so that the webhook TLS `Secret` object carries the metadata that your organization requires.

You can use `spec.controllerConfig.labels` and `spec.controllerConfig.annotations` to apply metadata to resources that the Operator creates for `trust-manager`. The Operator also copies those labels and annotations onto the webhook `Certificate` `spec.secretTemplate` field so that cert-manager propagates them to the `trust-manager-tls` `Secret` object.

Operator-managed labels such as `app` and `app.kubernetes.io/*` are always present. Manifest annotations that the Operator requires, such as `cert-manager.io/allow-direct-injection: "true"`, take precedence over conflicting values in `controllerConfig.annotations`. That annotation must remain `true` so that `cainjector` can populate the webhook `caBundle` field from the TLS `Secret` object.

When you remove a label or annotation from `controllerConfig`, the Operator removes that key from the `Certificate` `secretTemplate` field and from the `trust-manager-tls` `Secret` object when the Operator owns the key. The issued certificate material is not rotated solely because metadata changed.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed the cert-manager Operator for Red Hat OpenShift.

- You have enabled the `TrustManager` and created the `TrustManager` custom resource (CR) named `cluster`. For more information, see "Install the trust-manager operand".

</div>

<div>

<div class="title">

Procedure

</div>

1.  Edit the `TrustManager` CR by running the following command:

    ``` terminal
    $ oc edit trustmanagers.operator.openshift.io cluster
    ```

2.  Configure `spec.controllerConfig`, as shown in the following example:

    ``` yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: TrustManager
    metadata:
      name: cluster
    spec:
      controllerConfig:
        labels:
          environment: production
          team: platform
        annotations:
          example.com/managed-by: cert-manager-operator
      trustManagerConfig: {}
    # ...
    ```

</div>

<div>

<div class="title">

Verification

</div>

1.  Confirm that the webhook `Certificate` object includes the metadata on `secretTemplate` by running the following command:

    ``` terminal
    $ oc -n cert-manager get certificate trust-manager -o jsonpath='{.spec.secretTemplate}' | jq
    ```

2.  Confirm that the `trust-manager-tls` `Secret` object has the same labels by running the following command:

    ``` terminal
    $ oc -n cert-manager get secret trust-manager-tls --show-labels
    ```

3.  Confirm that the `trust-manager-tls` `Secret` object has the same annotations by running the following command:

    ``` terminal
    $ oc -n cert-manager get secret trust-manager-tls -o jsonpath='{.metadata.annotations}' | jq
    ```

</div>

# Applying the cluster TLS security profile to trust-manager

You can apply the cluster TLS security profile to the `trust-manager` validating webhook so that the webhook uses the same TLS settings as the rest of the cluster.

When the cluster `APIServer` `tlsAdherence` policy requires honoring the cluster profile, the Operator injects the matching TLS arguments into the `trust-manager` deployment. When adherence does not require enforcement, or the `APIServer` resource is unavailable, the Operator removes previously injected profile TLS arguments.

> [!NOTE]
> TLS profile enforcement for `trust-manager` depends on the cluster `apiserver.config.openshift.io/cluster` object and its `tlsAdherence` and `tlsSecurityProfile` fields. For broader cert-manager operand TLS adherence behavior, see the cert-manager Operator for Red Hat OpenShift release notes for cluster TLS security profile support.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed the cert-manager Operator for Red Hat OpenShift.

- You have enabled the `TrustManager` add-on and created the `TrustManager` custom resource (CR) named `cluster`. For more information, see "Install the trust-manager operand".

- The cluster exposes `apiserver.config.openshift.io/cluster` with a TLS security profile that your organization requires.

</div>

<div>

<div class="title">

Procedure

</div>

1.  Inspect the current cluster TLS configuration by running the following command:

    ``` terminal
    $ oc get apiserver cluster -o jsonpath='{.spec.tlsSecurityProfile}{"\n"}{.spec.tlsAdherence}{"\n"}'
    ```

2.  Set the cluster TLS security profile and adherence policy according to your platform documentation so that component TLS adherence is required for non-legacy components.

3.  Wait for the cert-manager Operator for Red Hat OpenShift to reconcile the `trust-manager` deployment.

</div>

<div>

<div class="title">

Verification

</div>

1.  Confirm that the `trust-manager` container arguments include the profile-derived TLS flags by running the following command:

    ``` terminal
    $ oc -n cert-manager get deploy trust-manager -o jsonpath='{.spec.template.spec.containers[0].args}' | jq
    ```

    Example flags for a TLS 1.2 profile include webhook cipher-suite and minimum-version arguments derived from the active cluster profile. For TLS 1.3 profiles, cipher-suite flags are omitted because they are not applicable.

2.  Confirm that the `trust-manager` pods rolled out after the profile change and that the `Ready` condition remains `True`.

</div>

# Network policies for the trust-manager operand

The cert-manager Operator for Red Hat OpenShift automatically creates `NetworkPolicy` objects that control traffic to and from `trust-manager` pods. You cannot enable or disable these policies by using the `TrustManager` CR.

When the `TrustManager` CR named `cluster` exists, the cert-manager Operator for Red Hat OpenShift creates four `NetworkPolicy` objects in the `cert-manager` namespace for `trust-manager` pods. These policies are applied automatically. There is no field on the `TrustManager` CR to enable or disable them, and they do not follow `CertManager.spec.defaultNetworkPolicy`.

The policies select only pods labeled `app: cert-manager-trust-manager`. Other workloads in the namespace, including core cert-manager pods, are unaffected.

| NetworkPolicy | Traffic |
|----|----|
| `trust-manager-deny-all` | Default deny for ingress and egress |
| `trust-manager-allow-egress-to-api-server` | Allow egress TCP 443 and 6443 |
| `trust-manager-allow-ingress-to-webhook` | Allow ingress TCP 6443 |
| `trust-manager-allow-ingress-to-metrics` | Allow ingress TCP 9402 |

Network policies for `trust-manager`

> [!NOTE]
> Deleting the `TrustManager` CR does not remove these network policies. If you need a complete cleanup, delete the policies manually after you remove the CR.
>
> If you edit or delete one of these reserved policies, the Operator restores the desired policy on the next reconcile.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have installed the cert-manager Operator for Red Hat OpenShift.

- You have created the `TrustManager` custom resource (CR) named `cluster`. For more information, see [Install the trust-manager operand](../../security/cert_manager_operator/cert-manager-trust-manager.xml#cert-manager-trust-manager-install_cert-manager-trust-manager).

</div>

<div>

<div class="title">

Procedure

</div>

1.  Create a YAML file, such as `trustmanager-cluster.yaml`, that defines the `TrustManager` custom resource (CR):

    ``` yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: TrustManager
    metadata:
      name: cluster
    spec:
      trustManagerConfig: {}
    ```

2.  Apply the YAML file to create the `TrustManager` CR:

    ``` terminal
    $ oc create -f trustmanager-cluster.yaml
    ```

    After you create the CR, the Operator automatically creates and applies the network policies for `trust-manager`.

3.  Optional: List the policies after the CR is `Ready` by running the following command:

    ``` terminal
    $ oc -n cert-manager get networkpolicy \
      trust-manager-deny-all \
      trust-manager-allow-egress-to-api-server \
      trust-manager-allow-ingress-to-webhook \
      trust-manager-allow-ingress-to-metrics
    ```

</div>

<div>

<div class="title">

Verification

</div>

1.  Confirm that each policy selects `app: cert-manager-trust-manager` by running the following command:

    ``` terminal
    $ oc -n cert-manager get networkpolicy trust-manager-deny-all -o jsonpath='{.spec.podSelector}' | jq
    ```

2.  Confirm that `Bundle` admission and target writes still succeed with the policies present. For example, create a `Bundle` object that writes a target `ConfigMap` object and verify that the target is synced.

3.  Optional: Confirm that `trust-manager` metrics remain reachable on TCP 9402 from a permitted client in the cluster.

</div>

# Uninstall the trust-manager operand

You can uninstall the trust-manager operand by deleting the TrustManager custom resource (CR). Deleting the TrustManager CR stops the operator from reconciling trust-manager resources, but does not automatically remove the trust-manager deployment or its associated resources.

You must manually delete these resources after deleting the CR if you need a complete cleanup.

<div>

<div class="title">

Prerequisites

</div>

- You have access to the cluster with `cluster-admin` privileges.

- You have enabled the trust manager feature.

- You have created the `TrustManager` custom resource.

</div>

<div>

<div class="title">

Procedure

</div>

1.  Delete any Bundle CRs that you created. Deleting a Bundle CR causes trust-manager to remove the corresponding target ConfigMap and Secret objects from the target namespaces.

    1.  Fetch the list of bundles created by running the following command:

        ``` terminal
        $ oc get Bundle
        ```

    2.  Delete each Bundle in the list by running the following command:

        ``` terminal
        $ oc delete Bundle <bundle_name>
        ```

2.  Delete the `TrustManager` custom resource by running the following command:

    ``` terminal
    $ oc delete TrustManager cluster
    ```

3.  Delete all the labeled resources to complete the cleanup:

    1.  Delete the namespace-scoped resources in the `cert-manager` namespace:

        ``` terminal
        $ oc delete deployments,services,serviceaccounts,configmaps,certificates,issuers -l "app.kubernetes.io/name=cert-manager-trust-manager" -n cert-manager
        ```

    2.  Delete the cluster-scoped resources:

        ``` terminal
        $ oc delete clusterroles,clusterrolebindings,validatingwebhookconfigurations -l "app.kubernetes.io/name=cert-manager-trust-manager"
        ```

    3.  If you configured a custom trust namespace, delete the role and role binding resources in that namespace:

        ``` terminal
        $ oc delete roles,rolebindings -l "app.kubernetes.io/name=cert-manager-trust-manager" -n <trust_namespace>
        ```

</div>

# Trust manager custom resource fields

You can configure the behavior of the trust-manager operand by modifying the `TrustManager` custom resource (CR).

The following table lists the parameters for configuring trust-manager settings.

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 11%" />
<col style="width: 55%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">Field</th>
<th style="text-align: left;">Type</th>
<th style="text-align: left;">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p><code>spec.controllerConfig.annotations</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies a list of key-value pairs to apply as annotations to all resources created for the trust manager deployment.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.controllerConfig.labels</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies a list of key-value pairs to apply as labels to all resources created for the trust manager deployment.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.affinity</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies the scheduling constraints for the trust manager pod. For more information, see <a href="https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/">Assigning Pods to Nodes</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.defaultCAPackage</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. Configures the default CA package for trust manager. When enabled, the Operator uses the OpenShift Container Platform trusted CA bundle injection mechanism.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.defaultCAPackage.policy</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies whether the default CA package feature is enabled. When set to <code>Enabled</code>, the Operator configures the trusted CA bundle to trust manager. When set to <code>Disabled</code>, no default CA package is configured. The default value is <code>Disabled</code>.</p>
<div class="note">
<div class="title">
&#10;</div>
<p>To enable the <code>useDefaultCAs: true</code> setting in your Bundle CR, you must set the value to <code>Enabled</code>.</p>
</div></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.filterExpiredCertificates</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies whether trust manager filters out expired certificates from trust bundles before distributing them. When set to <code>Enabled</code>, the expired certificates are removed from bundles. When set to <code>Disabled</code>, the expired certificates are included in bundles. The default value is <code>Disabled</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.filterNonCACerts</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Filters non-CA certificates from trust bundles. Allowed values are <code>Enabled</code> and <code>Disabled</code>. The default value is <code>Enabled</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.logFormat</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies the output format for trust manager logging. The supported formats are <code>text</code> and <code>json</code>. The default value is <code>text</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.logLevel</code></p></td>
<td style="text-align: left;"><p><code>integer</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies the verbosity of trust manager logging. The minimum value is <code>1</code> and the maximum value is <code>5</code>. The default value is <code>1</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.nodeSelector</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies the key-value pairs that limit which nodes can host the trust manager pod. You can specify a maximum of 50 node selectors. For more information, see <a href="https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/">Assigning Pods to Nodes</a>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.resources</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. Defines the compute resource requirements for the trust manager pod.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.secretTargets</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. Defines the configuration for writing trust bundles to <code>Secrets</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.secretTargets.authorizedSecrets</code></p></td>
<td style="text-align: left;"><p><code>array</code></p></td>
<td style="text-align: left;"><p>Optional. A list of specific secret names that trust manager is authorized to create and update.</p>
<div class="note">
<div class="title">
&#10;</div>
<p>If <code>spec.trustManagerConfig.secretTargets.policy</code> is set to <code>Custom</code>, you must specify a value. If <code>spec.trustManagerConfig.secretTargets.policy</code> is set to <code>Disabled</code>, you must not specify a value.</p>
</div></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.secretTargets.policy</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies whether trust manager can write trust bundles to <code>Secrets</code>. When set to <code>Disabled</code>, trust manager cannot write trust bundles to <code>Secrets</code>. When set to <code>Custom</code>, trust manager is granted permission to create and update only the secrets listed in the <code>authorizedSecrets</code> parameter. The default value is <code>Disabled</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.targetNamespaces</code></p></td>
<td style="text-align: left;"><p><code>array</code></p></td>
<td style="text-align: left;"><p>Optional. Limits the namespaces where <code>trust-manager</code> writes <code>Bundle</code> targets. When empty or omitted, targets can be written in all namespaces that match the <code>Bundle</code> selector. Maximum 50 namespaces. Removing a namespace from the list does not delete existing targets.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.tolerations</code></p></td>
<td style="text-align: left;"><p><code>array</code></p></td>
<td style="text-align: left;"><p>Optional. Allows the trust manager pod to be scheduled on nodes with specific taints. You can specify a maximum of 50 tolerations.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.trustNamespace</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Specifies the namespace where trust manager locates CA certificate sources, such as ConfigMaps and Secrets. This namespace must exist before you create the TrustManager custom resource. The default value is <code>cert-manager</code>.</p>
<div class="note">
<div class="title">
&#10;</div>
<p>You cannot change the value once set.</p>
</div></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. Configures the cert-manager <code>Certificate</code> object used for the <code>trust-manager</code> validating webhook.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS.approverPolicy.bootstrapResources</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Creates or removes the webhook <code>CertificateRequestPolicy</code> object and related RBAC. Allowed values are <code>Enabled</code> and <code>Disabled</code>. The default value is <code>Enabled</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS.certManager.certificateDuration</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Requested lifetime of the webhook certificate. Minimum <code>1h</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS.certManager.certificateRenewBefore</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Renew-before interval. Minimum <code>5m</code>. Must be shorter than the certificate lifetime.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS.certManager.certificateSignatureAlgorithm</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Must match the private key algorithm. The default value is <code>PureEd25519</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS.certManager.issuerRef</code></p></td>
<td style="text-align: left;"><p><code>object</code></p></td>
<td style="text-align: left;"><p>Optional. References an <code>Issuer</code> or <code>ClusterIssuer</code> object for the webhook certificate. When unset, the Operator uses a self-signed <code>Issuer</code> object. The issuer must populate <code>ca.crt</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS.certManager.privateKeyAlgorithm</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Allowed values are <code>RSA</code>, <code>ECDSA</code>, and <code>Ed25519</code>. The default value is <code>Ed25519</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS.certManager.privateKeyRotationPolicy</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Optional. Allowed values are <code>Always</code> and <code>Never</code>. The default value is <code>Always</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>spec.trustManagerConfig.webhookTLS.certManager.privateKeySize</code></p></td>
<td style="text-align: left;"><p><code>integer</code></p></td>
<td style="text-align: left;"><p>Optional. Key size for <code>RSA</code> or <code>ECDSA</code>. Ignored for <code>Ed25519</code>.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><code>status.certificateRequestPolicy</code></p></td>
<td style="text-align: left;"><p><code>string</code></p></td>
<td style="text-align: left;"><p>Name of the bootstrapped <code>CertificateRequestPolicy</code> object when bootstrap is enabled. Empty when bootstrap is disabled.</p></td>
</tr>
</tbody>
</table>

<div class="formalpara">

<div class="title">

Example `TrustManager` custom resource that uses the additional configuration fields

</div>

``` yaml
apiVersion: operator.openshift.io/v1alpha1
kind: TrustManager
metadata:
  name: cluster
spec:
  controllerConfig:
    labels:
      environment: production
      team: platform
    annotations:
      example.com/managed-by: cert-manager-operator
  trustManagerConfig:
    logLevel: 2
    logFormat: text
    trustNamespace: cert-manager
    targetNamespaces:
    - app-frontend
    - app-backend
    filterExpiredCertificates: Enabled
    filterNonCACerts: Enabled
    secretTargets:
      policy: Custom
      authorizedSecrets:
      - my-trust-bundle
    defaultCAPackage:
      policy: Enabled
    webhookTLS:
      certManager:
        certificateDuration: 8760h
        certificateRenewBefore: 720h
        privateKeyAlgorithm: Ed25519
        privateKeyRotationPolicy: Always
        certificateSignatureAlgorithm: PureEd25519
        # Optional custom issuer; omit to use the Operator self-signed Issuer.
        # issuerRef:
        #   name: my-webhook-ca
        #   kind: ClusterIssuer
        #   group: cert-manager.io
      approverPolicy:
        bootstrapResources: Enabled
```

</div>

# Additional resources

- [trust-manager usage](https://cert-manager.io/docs/trust/trust-manager/#usage)

- [Install the trust-manager operand](../../security/cert_manager_operator/cert-manager-trust-manager.xml#cert-manager-trust-manager-install_cert-manager-trust-manager)
