You can remove the custom metrics autoscaler from your OpenShift Container Platform cluster. After removing the Custom Metrics Autoscaler Operator, remove other components associated with the Operator to avoid potential issues.

> [!NOTE]
> Delete the `KedaController` custom resource (CR) first. If you do not delete the `KedaController` CR, OpenShift Container Platform can hang when you delete the `openshift-keda` project. If you delete the Custom Metrics Autoscaler Operator before deleting the CR, you are not able to delete the CR.

# Uninstall the Custom Metrics Autoscaler Operator

You can remove the custom metrics autoscaler from your OpenShift Container Platform cluster.

<div>

<div class="title">

Prerequisites

</div>

- The Custom Metrics Autoscaler Operator must be installed.

</div>

<div>

<div class="title">

Procedure

</div>

1.  Optional: If you enabled the HTTP add-on, use the OpenShift CLI (`oc`) to perform the following steps:

    1.  Delete the `InterceptorRoute` resources by running the following command:

        ``` terminal
        $ oc delete interceptorroutes.http.keda.sh --all --all-namespaces
        ```

        If the command reports that the resource type was not found, the HTTP add-on custom resource definition is not installed or not configured. Continue with the next step.

    2.  Delete any `ScaledObject` CRs:

        <div class="formalpara">

        <div class="title">

        Example command

        </div>

        ``` terminal
        $ oc delete scaledobjects --all --all-namespaces
        ```

        </div>

2.  In the OpenShift Container Platform web console, click **Ecosystem** → **Installed Operators**.

3.  Switch to the **openshift-keda** project.

4.  Remove the `KedaController` custom resource. Deleting this resource also removes the HTTP add-on components when the add-on is enabled.

    1.  Find the **CustomMetricsAutoscaler** Operator and click the **KedaController** tab.

    2.  Find the custom resource, and then click **Delete KedaController**.

    3.  Click **Uninstall**.

5.  Remove the Custom Metrics Autoscaler Operator:

    1.  Click **Ecosystem** → **Installed Operators**.

    2.  Find the **CustomMetricsAutoscaler** Operator and click the Options menu ![kebab](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABsAAAAjCAIAAADqn+bCAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAA+0lEQVRIie2WMQqEMBBFJ47gUXRBLyBYqbUXULCx9CR2XsAb6AlUEM9kpckW7obdZhwWYWHXX/3i8TPJZEKEUgpOlXFu3JX4V4kmB2qaZhgGKSUiZlkWxzEBC84N9zxv27bdO47Tti0Bs3at4wBgXVca/lJnfN/XPggCGmadIwAsywIAiGhZFk1ydy2EYJKgGCqK4vZUVVU0zKpxnmftp2mi4S/1GhG1N82DMWNNYVmW4zgqpRAxTVMa5t4evlg11nXd9/1eY57nSZIQMKtG13WllLu3bbvrOgJmdUbHwfur8Xniqw6Hh5UYRdGDNowwDA+WvP4UV+JPJ94B1gKUWcTOCT0AAAAASUVORK5CYII=) and select **Uninstall Operator**.

    3.  Click **Uninstall**.

6.  Optional: Use the OpenShift CLI to remove the custom metrics autoscaler components:

    1.  Delete the custom metrics autoscaler CRDs:

        - `clustertriggerauthentications.keda.sh`

        - `kedacontrollers.keda.sh`

        - `scaledjobs.keda.sh`

        - `scaledobjects.keda.sh`

        - `triggerauthentications.keda.sh`

        ``` terminal
        $ oc delete crd clustertriggerauthentications.keda.sh kedacontrollers.keda.sh scaledjobs.keda.sh scaledobjects.keda.sh triggerauthentications.keda.sh
        ```

        Deleting the CRDs removes the associated roles, cluster roles, and role bindings. However, there might be a few cluster roles that must be manually deleted.

    2.  List any custom metrics autoscaler cluster roles:

        ``` terminal
        $ oc get clusterrole | grep keda.sh
        ```

    3.  Delete the listed custom metrics autoscaler cluster roles. For example:

        ``` terminal
        $ oc delete clusterrole.keda.sh-v1alpha1-admin
        ```

    4.  List any custom metrics autoscaler cluster role bindings:

        ``` terminal
        $ oc get clusterrolebinding | grep keda.sh
        ```

    5.  Delete the listed custom metrics autoscaler cluster role bindings. For example:

        ``` terminal
        $ oc delete clusterrolebinding.keda.sh-v1alpha1-admin
        ```

7.  Delete the custom metrics autoscaler project:

    ``` terminal
    $ oc delete project openshift-keda
    ```

8.  Delete the Cluster Metric Autoscaler Operator:

    ``` terminal
    $ oc delete operator/openshift-custom-metrics-autoscaler-operator.openshift-keda
    ```

</div>
