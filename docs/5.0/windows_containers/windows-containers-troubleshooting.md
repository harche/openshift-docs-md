You can troubleshoot Windows container workload issues to ensure that your Windows nodes are running correctly in your cluster.

# Windows Machine Config Operator does not install

If you have completed the process of installing the Windows Machine Config Operator (WMCO), but the Operator is stuck in the `InstallWaiting` phase, your issue is likely caused by a networking issue.

The WMCO requires your OpenShift Container Platform cluster to be configured with hybrid networking using OVN-Kubernetes; the WMCO cannot complete the installation process without hybrid networking available. This is necessary to manage nodes on multiple operating systems (OS) and OS variants. This must be completed during the installation of your cluster.

# Investigate why a Windows machine does not become a compute node

There are various reasons why a Windows Machine does not become a compute node. The best way to investigate this problem is to collect the Windows Machine Config Operator (WMCO) logs.

<div>

<div class="title">

Prerequisites

</div>

- You installed the Windows Machine Config Operator (WMCO) using Operator Lifecycle Manager (OLM).

- You have created a Windows compute machine set.

</div>

<div>

<div class="title">

Procedure

</div>

- Run the following command to collect the WMCO logs:

  ``` terminal
  $ oc logs -f deployment/windows-machine-config-operator -n openshift-windows-machine-config-operator
  ```

</div>

# Windows node access methods

You cannot use the `oc debug node` command to access Windows nodes because it requires running a privileged pod, which Windows does not support. Instead, access a Windows node by using secure shell (SSH) or Remote Desktop Protocol (RDP) through an SSH bastion.

## Access a Windows node by using SSH

You can access a Windows node by using a secure shell (SSH).

<div>

<div class="title">

Prerequisites

</div>

- You have installed the Windows Machine Config Operator (WMCO) using Operator Lifecycle Manager (OLM).

- You have created a Windows compute machine set.

- You have added the key used in the `cloud-private-key` secret and the key used when creating the cluster to the ssh-agent. For security reasons, remember to remove the keys from the ssh-agent after use.

- You have connected to the Windows node [using an `ssh-bastion` pod](https://access.redhat.com/solutions/4073041).

</div>

<div>

<div class="title">

Procedure

</div>

- Access the Windows node by running the following command:

  ``` terminal
  $ ssh -t -o StrictHostKeyChecking=no -o ProxyCommand='ssh -A -o StrictHostKeyChecking=no \
      -o ServerAliveInterval=30 -W %h:%p core@$(oc get service --all-namespaces -l run=ssh-bastion \
      -o go-template="{{ with (index (index .items 0).status.loadBalancer.ingress 0) }}{{ or .hostname .ip }}{{end}}")' <username>@<windows_node_internal_ip>
  ```

  where:

  `<username>`
  Specifies the cloud provider username, such as `Administrator` for Amazon Web Services (AWS) or `capi` for Microsoft Azure.

  `<windows_node_internal_ip>`
  Specifies the internal IP address of the node, which can be discovered by running the following command:

  ``` terminal
  $ oc get nodes <node_name> -o jsonpath={.status.addresses[?\(@.type==\"InternalIP\"\)].address}
  ```

</div>

## Access a Windows node by using RDP

You can access a Windows node by using a Remote Desktop Protocol (RDP).

<div>

<div class="title">

Prerequisites

</div>

- You installed the Windows Machine Config Operator (WMCO) using Operator Lifecycle Manager (OLM).

- You have created a Windows compute machine set.

- You have added the key used in the `cloud-private-key` secret and the key used when creating the cluster to the ssh-agent. For security reasons, remember to remove the keys from the ssh-agent after use.

- You have connected to the Windows node [using an `ssh-bastion` pod](https://access.redhat.com/solutions/4073041).

</div>

<div>

<div class="title">

Procedure

</div>

1.  Run the following command to set up an SSH tunnel:

    ``` terminal
    $ ssh -L 2020:<windows_node_internal_ip>:3389 \
        core@$(oc get service --all-namespaces -l run=ssh-bastion -o go-template="{{ with (index (index .items 0).status.loadBalancer.ingress 0) }}{{ or .hostname .ip }}{{end}}")
    ```

    where:

    `<windows_node_internal_ip>`
    Specifies the internal IP address of the node, which can be discovered by running the following command:

    ``` terminal
    $ oc get nodes <node_name> -o jsonpath={.status.addresses[?\(@.type==\"InternalIP\"\)].address}
    ```

2.  From within the resulting shell, SSH into the Windows node and run the following command to create a password for the user:

    ``` terminal
    C:\> net user <username> *
    ```

    Specify the cloud provider user name, such as `Administrator` for AWS or `capi` for Azure. You can now remotely access the Windows node at `localhost:2020` using an RDP client.

</div>

# Collect Kubernetes node logs for Windows containers

Windows container logging works differently than Linux container logging. The Kubernetes node logs for Windows workloads are streamed to the `C:\var\log` directory by default. Therefore, you must gather the Windows node logs from that directory.

The `windows-exporter` process collects metrics from Windows process runs without a `kube-log-runner` wrapper and writes its log file directly to `C:\var\log\windows_exporter\windows_exporter.log`.

<div>

<div class="title">

Prerequisites

</div>

- You installed the Windows Machine Config Operator (WMCO) using Operator Lifecycle Manager (OLM).

- You have a Windows node configured by the WMCO in your cluster.

</div>

<div>

<div class="title">

Procedure

</div>

- List the available directories in C:\var\log on Windows nodes by running the following command:

  ``` terminal
  $ oc adm node-logs -l kubernetes.io/os=windows --path=/
  ```

  To list files in a directory, set `--path` to that directory. To display a log file, set `--path` to the file path relative to the `C:\var\log` directory.

  <div class="formalpara">

  <div class="title">

  Example output

  </div>

  ``` terminal
  windows-worker-1.example.com containers/
  windows-worker-1.example.com hybrid-overlay/
  windows-worker-1.example.com kube-proxy/
  windows-worker-1.example.com kubelet/
  windows-worker-1.example.com pods/
  windows-worker-1.example.com wicd/
  windows-worker-1.example.com windows_exporter/
  ```

  </div>

  You can now list files in the directories by using the same command and view the individual log files.

  For example, to view the Windows exporter logs, run the following command:

  ``` terminal
  $ oc adm node-logs -l kubernetes.io/os=windows --path=/windows_exporter/windows_exporter.log
  ```

</div>

# Collect Windows application event logs

The `Get-WinEvent` shim on the kubelet `logs` endpoint can be used to collect application event logs from Windows machines.

<div>

<div class="title">

Prerequisites

</div>

- You installed the Windows Machine Config Operator (WMCO) using Operator Lifecycle Manager (OLM).

- You have created a Windows compute machine set.

</div>

<div>

<div class="title">

Procedure

</div>

- To view logs from all applications logging to the event logs on the Windows machine, run:

  ``` terminal
  $ oc adm node-logs -l kubernetes.io/os=windows --path=journal
  ```

  The same command is executed when collecting logs with `oc adm must-gather`.

  Other Windows application logs from the event log can also be collected by specifying the respective service with a `-u` flag. For example, you can run the following command to collect logs for the containerd container runtime service:

  ``` terminal
  $ oc adm node-logs -l kubernetes.io/os=windows --path=journal -u containerd
  ```

</div>

# Collect containerd logs for Windows containers

The Windows containerd container service does not stream log data to stdout, but instead, it streams log data to the Windows event log. You can view the containerd event logs to investigate issues you think might be caused by the Windows containerd container service.

<div>

<div class="title">

Prerequisites

</div>

- You installed the Windows Machine Config Operator (WMCO) using Operator Lifecycle Manager (OLM).

- You have created a Windows compute machine set.

</div>

<div>

<div class="title">

Procedure

</div>

- View the containerd logs by running the following command:

  ``` terminal
  $ oc adm node-logs -l kubernetes.io/os=windows --path=containerd
  ```

</div>

# Additional resources

- [Configuring hybrid networking](../networking/ovn_kubernetes_network_provider/configuring-hybrid-networking.xml#configuring-hybrid-ovnkubernetes)

- [Containers on Windows troubleshooting (Microsoft documentation)](https://docs.microsoft.com/en-us/virtualization/windowscontainers/troubleshooting)

- [Troubleshoot host and container image mismatches (Microsoft documentation)](https://docs.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/update-containers#troubleshoot-host-and-container-image-mismatches)

- [Common Kubernetes problems with Windows (Microsoft documentation)](https://docs.microsoft.com/en-us/virtualization/windowscontainers/kubernetes/common-problems)
