OpenShift Container Platform ([RHBA-2026:1481](https://access.redhat.com/errata/RHBA-2026:1481)) is now available. Before working with this release, familiarize yourself with the new features, changes, and known issues that pertain to OpenShift Container Platform 4.17 are included in this topic.

Red Hat OpenShift Container Platform provides developers and IT organizations with a hybrid cloud application platform for deploying both new and existing applications on secure, scalable resources with minimal configuration and management. OpenShift Container Platform supports a wide selection of programming languages and frameworks, such as Java, JavaScript, Python, Ruby, and PHP.

Built on Red Hat Enterprise Linux (RHEL) and Kubernetes, OpenShift Container Platform provides a more secure and scalable multitenant operating system for today’s enterprise-class applications, while delivering integrated application runtimes and libraries. OpenShift Container Platform enables organizations to meet security, privacy, compliance, and governance requirements.

# About this release

OpenShift Container Platform 4.17 release uses [Kubernetes 1.34](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.34.md) with CRI-O runtime. New features, changes, and known issues that pertain to OpenShift Container Platform 4.17 are included in this topic.

OpenShift Container Platform 4.17 clusters are available at <https://console.redhat.com/openshift>. From the Red Hat Hybrid Cloud Console, you can deploy OpenShift Container Platform clusters to either on-premises or cloud environments.

You must use RHCOS machines for the control plane and for the compute machines.

Starting from OpenShift Container Platform 4.14, the Extended Update Support (EUS) phase for even-numbered releases increases the total available lifecycle to 24 months on all supported architectures, including `x86_64`, 64-bit ARM (`aarch64`), IBM Power® (`ppc64le`), and IBM Z® (`s390x`) architectures. Beyond this, Red Hat also offers a 12-month additional EUS add-on, denoted as *Additional EUS Term 2*, that extends the total available lifecycle from 24 months to 36 months. The Additional EUS Term 2 is available on all architecture variants of OpenShift Container Platform. For more information about support for all versions, see the [Red Hat OpenShift Container Platform Life Cycle Policy](https://access.redhat.com/support/policy/updates/openshift).

OpenShift Container Platform is designed for FIPS. When running Red Hat Enterprise Linux (RHEL) or Red Hat Enterprise Linux CoreOS (RHCOS) booted in FIPS mode, OpenShift Container Platform core components use the RHEL cryptographic libraries that have been submitted to NIST for FIPS 140-2/140-3 Validation on only the `x86_64`, `ppc64le`, and `s390x` architectures.

For more information about the NIST validation program, see [Cryptographic Module Validation Program](https://csrc.nist.gov/Projects/cryptographic-module-validation-program/validated-modules). For the latest NIST status for the individual versions of RHEL cryptographic libraries that have been submitted for validation, see [Compliance Activities and Government Standards](https://access.redhat.com/articles/2918071#fips-140-2-and-fips-140-3-2).

# OpenShift Container Platform layered and dependent component support and compatibility

You can familiarize yourself with the scope of support for layered and dependent components of OpenShift Container Platform, which changes independently of the OpenShift Container Platform version.

To determine the current support status and compatibility for an add-on, refer to its release notes. For more information, see the [Red Hat OpenShift Container Platform Life Cycle Policy](https://access.redhat.com/support/policy/updates/openshift).

# New features and enhancements

Before working with this release, familiarize yourself with the new features included in the OpenShift Container Platform4.17 release.

## API server

Dynamic updates to storage performance parameters by using VolumeAttributesClass
Before this release, updating storage performance parameters such as IOPS or throughput often required manual volume reprovisioning, complex snapshot migrations, or application downtime. With this release, OpenShift Container Platform supports the `VolumeAttributesClass` (VAC) API, enabling you to modify and dynamically scale storage parameters by updating the VAC assigned to a `PersistentVolumeClaim` (PVC). This support allows on-demand performance tuning without service interruption.

## Authentication and authorization

Using the Azure `kubelogin` plugin for direct authentication with Microsoft Entra ID
Red Hat tested authenticating to OpenShift Container Platform by using the Azure `kubelogin` plugin. This validation covers environments where Microsoft Entra ID is configured as the external OIDC provider for direct authentication. The following login modes for `kubelogin` were tested:

- Device code grant

- Service principal authentication

- Interactive web browser flow

For more information, see [Enabling direct authentication with an external OIDC identity provider](../authentication/external-auth.xml#external-auth).

ConsoleLink support for email links
The `ConsoleLink` Custom Resource Definition supports `mailto:` links. The contact email link displays in the **User menu** under the **username** and opens the default email client with the email address prefilled.

``` yaml
apiVersion: console.openshift.io/v1
kind: ConsoleLink
metadata:
  name: example-contact-mail
spec:
  href: 'mailto:support@example.com'
  location: UserMenu
  text: Contact Mail Link
```

Impersonating a user with multiple group memberships in the console
Cluster administrators can impersonate a user with multiple group memberships at the same time in the OpenShift web console. This supports reproducing effective permissions for RBAC troubleshooting.

Customizing the Code Editor theme and font size in the console
With this update, users can customize the Code Editor theme and adjust the font size. By default, the Code Editor theme follows the active OpenShift Console theme, but users can now set it independently. These options improve productivity and reduce the need for frequent changes.

Quick starts for Trusted Profile Analyzer and Trusted Artifact Signer
With this update, the OpenShift Console adds two quick starts for Trusted Profile Analyzer and Trusted Artifact Signer to the Overview page, making them easier to find and use. This change simplifies the user journey, improves the user experience, and strengthens product integration by highlighting Red Hat’s security ecosystem within the platform.

Grouping Helm charts under the Ecosystem header
Before this update, the OpenShift Console introduced the unified view in 4.19, and the **Helm** UI displayed in the **Core platform** view but outside the **Ecosystem** menu. With this update, the OpenShift Console displays **Helm** under **Ecosystem**, centralizing software management navigation in one location within the unified view.

## Autoscaling

Network policy support for Autoscaling Operators
The following Operators now have multiple network policies that control network traffic to and from the Operator and operand pods. These policies restrict traffic to only traffic that is explicitly allowed or required.

- Cluster Resource Override Operator

- Cluster Autoscaler

- Vertical Pod Autoscaler

- Horizontal Pod Autoscaler

Applying VPA recommendations without pod re-creation
You can now configure a Vertical Pod Autoscaler Operator (VPA) in the `InPlaceOrRecreate` mode. In this mode, the VPA attempts to apply the recommended updates without re-creating pods. If the VPA is unable to update the pods in place, the VPA falls back to re-creating the pods. For more information, see [About the Vertical Pod Autoscaler Operator modes](../nodes/pods/nodes-pods-vertical-autoscaler.xml#nodes-pods-vertical-autoscaler-modes_nodes-pods-vertical-autoscaler).

Cluster Autoscaler Operator can now cordon nodes before removing the node
By default, when the Cluster Autoscaler Operator removes a node, it does not cordon the node when draining the pods from the node. You can configure the Operator to cordon the node before draining and moving the pods. For more information, see [About the cluster autoscaler](../machine_management/applying-autoscaling.xml#cluster-autoscaler-about_applying-autoscaling).

## Edge computing

ClusterInstance CR replaces SiteConfig CR for GitOps ZTP deployments
In earlier releases, the `SiteConfig` custom resource (CR) was deprecated. This release removes support for the `SiteConfig` CR. You must now use the `ClusterInstance` CR to deploy managed clusters with GitOps ZTP. For more information, see [Deploying a managed cluster with ClusterInstance and GitOps ZTP](../edge_computing/ztp-deploying-far-edge-sites.xml#ztp-deploying-far-edge-sites).

Support for removing devices and device classes from a volume group
You can remove the device paths in the `deviceSelector.paths` field and the `deviceClass` object from the `LVMCluster` resource. For more information, see [About removing devices and device classes from a volume group](../storage/persistent_storage_local/persistent-storage-using-lvms.xml#about-removing-devices-deviceclasses-from-a-vg_logical-volume-manager-storage)

## etcd

Manage etcd size by limiting the time-to-live (TTL) duration for Kubernetes events (Technology Preview)
With this release, you can manage etcd size by setting the `eventTTLMinutes` property. Having too many stale Kubernetes events in an etcd database can degrade performance. By setting the `eventTTLMinutes` property, you can specify how long an event can stay in the database before it is purged. For more information, see [Managing etcd size by limiting the duration of Kubernetes events](../etcd/etcd-performance.xml#etcd-customize-ttl_etcd-performance).

## Extensions (OLM v1)

Cluster extension support for webhooks in bundles
With this update, OLM v1 supports Operators that use webhooks for validation, mutation, or conversion. For more information, see [Webhook support](../extensions/ce/olmv1-supported-extensions.xml#olmv1-webhook-support_olmv1-supported-extensions).

Support for `SingleNamespace` and `OwnNamespace` install modes by using the configuration API (Technology Preview)
If an Operator supports the `SingleNamespace` or `OwnNamespace` install modes, you can configure the Operator to watch a specified namespace. For more information, see [Extension configuration](../extensions/ce/olmv1-configuring-extensions.xml#olmv1-config-api_olmv1-configuring-extensions).

OLM v1 software catalog in the web console (Technology Preview)
With this update, you can preview the OLM v1 software catalog in the web console. Select **Ecosystem** → **Software Catalog** → **Operators** to preview this feature. To see the OLM (Classic) software catalog, click the **Enable OLM v1 (Tech Preview)** toggle.

## IBM Power

The IBM Power® release on OpenShift Container Platform 4.17 adds improvements and new capabilities to OpenShift Container Platform components
This release introduces support for the following features on IBM Power:

- Enable Installer-Provisioned Infrastructure (IPI) support for PowerVC \[Technology Preview\]

- Enable Spyre Accelerator on IBM Power®

The IBM Power® release for OpenShift Container Platform 4.17 adds support for the following operator
- CIFS/SMB CSI Driver Operator

- Kernel Module Management Operator (KMMO)

- Red Hat build of Kueue

> [!IMPORTANT]
> When using `kdump` on IBM Power®, the following limitations apply:
>
> - Firmware-assisted dump (`fadump`) is not supported.
>
> - Persistent memory dump is not supported.

## IBM Z and IBM LinuxONE

The IBM Z® and IBM® LinuxONE release on OpenShift Container Platform 4.17 adds improvements and new capabilities to OpenShift Container Platform components
This release introduces support for the following features on IBM Z® and IBM® LinuxONE:

- Enable Spyre Accelerator on IBM Z®

The IBM Z® release for OpenShift Container Platform 4.17 adds support for the following operator
- Kernel Module Management Operator (KMMO)

- Red Hat build of Kueue

## Installation and update

Restricting service account impersonation to the compute nodes service account
When you install a Google Cloud and configure it to use Google Cloud Workload Identity, you can now restrict the Google Cloud `iam.serviceAccounts.actAs` permission that the Cloud Credential Operator utility grants the Machine API controller service account at the project level to only the compute nodes service account.

For more information, see [Restricting service account impersonation to the compute nodes service account](../installing/installing_gcp/installing-gcp-customizations.xml#restricting-sa-impersonation-compute-sa-gcp_installing-gcp-customizations).

Configuring image mode for OpenShift during installation is now supported
You can now apply a custom layered image to your nodes during OpenShift Container Platform installation. For more information, see [Applying a custom layered image during OpenShift Container Platform installation](../machine_configuration/mco-coreos-layering.xml#coreos-layering-install-time_mco-coreos-layering).

Installing a cluster on Google Cloud with a user-provisioned DNS is generally available
You can enable a user-provisioned domain name server (DNS) instead of the default cluster-provisioned DNS solution. For example, your organization’s security policies might not allow the use of public DNS services such as Google Cloud DNS. You can manage your DNS only for the IP addresses of the API and Ingress servers. If you use this feature, you must provide your own DNS solution that includes records for `api.<cluster_name>.<base_domain>.` and `*.apps.<cluster_name>.<base_domain>.`.

Installing a cluster on Google Cloud with a user-provisioned DNS was introduced in OpenShift Container Platform 4.19 with Technology Preview status. In OpenShift Container Platform 4.17, it is now generally available.

For more information, see [Enabling a user-managed DNS](../installing/installing_gcp/installing-restricted-networks-gcp-installer-provisioned.xml#installation-gcp-enabling-user-managed-DNS_installing-restricted-networks-gcp-installer-provisioned) and [Provisioning your own DNS records](../installing/installing_gcp/installing-restricted-networks-gcp-installer-provisioned.xml#installation-gcp-provisioning-own-dns-records_installing-restricted-networks-gcp-installer-provisioned).

Installing a cluster on Microsoft Azure uses Marketplace images by default
As of this update, the OpenShift Container Platform installation program uses Marketplace images by default when installing a cluster on Azure. This speeds up the installation by removing the need to upload a virtual hard disk to Azure and create an image during installation. This feature is not supported on Azure Stack Hub, or for Azure installations that use Confidential VMs.

The ccoctl utility supports preserving custom Microsoft Azure role assignments
The Cloud Credential Operator utility (`ccoctl`) can now preserve custom role assignments by using the `--preserve-existing-roles` flag. Previously, the tool removed role assignments that were not defined in the CredentialsRequest, including those manually added by administrators.

Managing your own firewall rules when installing a cluster on Google Cloud into an existing VPC
As of this update, you can manage your own firewall rules when installing a cluster on Google Cloud into an existing VPC by enabling the `firewallRulesManagement` parameter in the `install-config.yaml` file. You can limit the permissions that you grant to the installation program by managing your own firewall rules.

For more information, see [Managing your own firewall rules](../installing/installing_gcp/installing-gcp-account.xml#installation-gcp-user-managed-firewall-rules_installing-gcp-account).

The `ccoctl` utility supports Amazon Web Services permissions boundaries
The Cloud Credential Operator utility (`ccoctl`) now supports attaching an AWS permissions boundary to the IAM roles that it creates. You can use this feature to meet organizational security requirements that restrict the maximum permissions of created roles.

Throughput customization for Amazon Web Services gp3 drives
With this update, you can now customize the maximum throughput for gp3 `rootVolume` drives when installing a cluster on Amazon Web Services. This customization is set by modifying the `compute.platform.aws.rootVolume.throughput` or `controlPlane.platform.aws.rootVolume.throughput` parameters in the `install-config.yaml` file.

For more information, see [Optional AWS configuration parameters](../installing/installing_aws/installation-config-parameters-aws.xml#installation-configuration-parameters-optional-aws_installation-config-parameters-aws).

Support for VMware vSphere Foundation 9 and VMware Cloud Foundation 9
You can now install OpenShift Container Platform on VMware vSphere Foundation (VVF) 9 and VMware Cloud Foundation (VCF) 9.

> [!NOTE]
> The following additional VCF and VVF components are outside the scope of Red Hat support:
>
> - Management: VCF Operations, VCF Automation, VCF Fleet Management, and VCF Identity Broker.
>
> - Networking: VMware NSX Container Plugin (NCP).
>
> - Migration: VMware HCX.

Support for installing OpenShift Container Platform on Oracle Database Appliance (ODA)
With this update, you can install a cluster on Oracle Database Appliance using the Assisted Installer.

For more information, see [Installing a cluster on Oracle Database Appliance by using the Assisted Installer](../installing/installing_oda/installing-oda-assisted.xml#installing-oda-assisted-installer).

Installing a dual-stack cluster on Red Hat OpenStack Platform (RHOSP) when the machine network is IPv6-only
From RHOSP 17.1, you can deploy a dual-stack OpenShift Container Platform cluster when your RHOSP machine network is IPv6-only; the cluster still uses IPv4 for internal cluster and service networks.

For more information, see [Configuring a cluster with dual-stack networking](../installing/installing_openstack/installing-openstack-installer-custom.xml#install-osp-dualstack_installing-openstack-installer-custom).

Installing a cluster on AWS with a user-provisioned DNS (Technology Preview)
You can enable a user-provisioned domain name server (DNS) instead of the default cluster-provisioned DNS solution. For example, your organization’s security policies might not allow the use of public DNS services such as Amazon Web Services (AWS) DNS. As a result, you can manage the API and Ingress DNS records in your own system rather than adding the records to the DNS of the cloud. If you use this feature, you must provide your own DNS solution that includes records for `api.<cluster_name>.<base_domain>.` and `*.apps.<cluster_name>.<base_domain>.`. Enabling a user-provisioned DNS is available as a Technology Preview feature.

For more information, see [Enabling a user-managed DNS](../installing/installing_aws/ipi/installing-aws-customizations.xml#installation-aws-enabling-user-managed-DNS_installing-aws-customizations) and [Provisioning your own DNS records](../installing/installing_aws/ipi/installing-aws-customizations.xml#installation-aws-provisioning-own-dns-records_installing-aws-customizations).

Installing a cluster on Microsoft Azure using NAT Gateways
With this update, you can install a cluster on Azure using NAT Gateways as your outbound routing strategy. NAT Gateways can minimize the risk of SNAT port exhaustion that can occur with other outbound routing strategies. You can configure NAT Gateways using the `platform.azure.outboundType` parameter in the `install-config.yaml` file.

For more information, see [Additional Azure configuration parameters](../installing/installing_azure/installation-config-parameters-azure.xml#installation-configuration-parameters-additional-azure_installation-config-parameters-azure).

Installing a cluster using Google Cloud private and restricted API endpoints
With this release, you can use Google Cloud Private Service Connect (PSC) endpoints when installing your OpenShift Container Platform cluster so that your installation meets your organization’s strict regulatory policies.

For more information, see [Optional configuration parameters](../installing/installing_gcp/installation-config-parameters-gcp.xml#installation-configuration-parameters-optional_installation-config-parameters-gcp).

Dell iDRAC10 supported for bare metal installation using Redfish virtual media
Dell iDRAC10 versions 1.20.25.00, 1.20.60.50, and 1.20.70.50 have been tested and verified to work for installer-provisioned OpenShift Container Platform clusters deployed by using Redfish virtual media. iDRAC10 has not been tested with installations that use a provisioning network. For more information, see [Firmware requirements for installing with virtual media](../installing/installing_bare_metal/ipi/ipi-install-prerequisites.xml#ipi-install-firmware-requirements-for-installing-with-virtual-media_ipi-install-prerequisites).

Providing a local or self-signed CA certificate for Baseboard Management Controllers (BMCs) when installing a cluster on bare metal
With this update, you can provide your own local or self-signed CA certificate to secure communication with BMCs when installing a cluster on bare metal. You can configure this certificate using the `platform.baremetal.bmcCACert` parameter in the install-config.yaml file. If you do not use a trusted CA certificate, you can secure BMC communication by providing your own CA certificate. You can also configure a local or self-signed CA certificate after installation, whether the cluster was installed with a different BMC CA certificate or with no BMC CA certificate.

For more information, see [Additional installation configuration parameters](../installing/installing_bare_metal/ipi/ipi-install-installation-workflow.xml#additional-install-config-parameters_ipi-install-installation-workflow) and [Configuring a local or self-signed Baseboard Management Controller CA certificate](../installing/installing_bare_metal/bare-metal-postinstallation-configuration.xml#bare-metal-self-signed-cert-post-install_bare-metal-postinstallation-configuration).

Running firmware upgrades for hosts in deployed bare metal clusters (Generally Available)
For hosts in deployed bare metal clusters, you can update firmware attributes and the firmware image. As a result, you can run firmware upgrades and update BIOS settings for hosts that are already provisioned without fully deprovisioning them. Performing a live update to the `HostFirmwareComponents`, `HostFirmareSettings`, or `HostUpdatePolicy` resource can be a destructive and destabilizing action. Perform these updates only after careful consideration.

This feature was introduced in OpenShift Container Platform 4.18 with Technology Preview status. This feature is now supported as generally available in OpenShift Container Platform 4.17.

For more information, see [Performing a live update to the HostFirmwareSettings resource](../installing/installing_bare_metal/bare-metal-postinstallation-configuration.xml#bmo-performing-a-live-update-to-the-hostfirmwaresettings-resource_bare-metal-postinstallation-configuration), [Performing a live update to the HostFirmwareComponents resource](../installing/installing_bare_metal/bare-metal-postinstallation-configuration.xml#bmo-performing-a-live-update-to-the-hostfirmwarecomponents-resource_bare-metal-postinstallation-configuration), and [Setting the HostUpdatePolicy resource](../installing/installing_bare_metal/bare-metal-postinstallation-configuration.xml#bmo-setting-the-hostupdatepolicy-resource_bare-metal-postinstallation-configuration).

Testing for Amazon Web Services m7 instance type
As of OpenShift Container Platform 4.21, m7 instance types have been tested for installations on Amazon Web Services. For more information about tested instance types, see [Tested instance types for AWS](../installing/installing_aws/ipi/installing-aws-customizations.xml#installation-aws-tested-machine-types_installing-aws-customizations).

Installing a cluster on Microsoft Azure with a user-provisioned DNS (Technology Preview)
You can enable a user-provisioned domain name server (DNS) instead of the default cluster-provisioned DNS solution. For example, your organization’s security policies might not allow the use of public DNS services such as Microsoft Azure DNS. You can manage your DNS only for the IP addresses of the API and Ingress servers. If you use this feature, you must provide your own DNS solution that includes records for `api.<cluster_name>.<base_domain>.` and `*.apps.<cluster_name>.<base_domain>.`. Enabling a user-provisioned DNS is available as a Technology Preview feature.

For more information, see [Enabling a user-managed DNS](../installing/installing_azure/ipi/installing-restricted-networks-azure-installer-provisioned.xml#installation-azure-enabling-user-managed-DNS_installing-restricted-networks-azure-installer-provisioned) and [Provisioning your own DNS records](../installing/installing_azure/ipi/installing-azure-customizations.xml#installation-azure-provisioning-own-dns-records_installing-azure-customizations).

Updated minimum version requirements for Nutanix AOS and Prism Central
With this release, the minimum supported versions for Nutanix AOS and Prism Central are updated to version 7.3 or later. Ensure that your Nutanix environment meets these requirements before installing OpenShift Container Platform.

For more information, see [Nutanix version requirements](../installing/installing_nutanix/preparing-to-install-on-nutanix.xml#installation-nutanix-infrastructure_preparing-to-install-on-nutanix).

## Machine Config Operator

Boot image management for Azure and vSphere clusters promoted to GA
Updating boot images has been promoted to GA for Microsoft Azure and VMware vSphere clusters. For more information, see [Boot image management](../machine_configuration/mco-update-boot-images.xml#mco-update-boot-images).

Configuring image mode for OpenShift during installation is now supported
You can now apply a custom layered image to your nodes during OpenShift Container Platform installation. For more information, see [Applying a custom layered image during OpenShift Container Platform installation](../machine_configuration/mco-coreos-layering.xml#coreos-layering-install-time_mco-coreos-layering).

Image mode for OpenShift status reporting improvements
The output of the `oc describe machineconfignodes <mcp_name>` now contains an `ImageBuildDegraded` error that indicates if an image mode for OpenShift failed. For more information, see [About node status during updates](../machine_configuration/index.xml#checking-mco-node-status_machine-config-overview).

Image mode for OpenShift status reporting improvements (Technology preview)
The `oc describe machineconfigpool <mcp_name>` output, as a Technology Preview feature, now includes the following fields that report the status of machine config updates when image mode for OpenShift is enabled:

- `Spec.ConfigImage.DesiredImage`. This is the desired image for that node.

- `Status.ConfigImage.CurrentImage`. This is the current image on that node.

- `Status.Conditions.ImagePulledFromRegistry`. This reports whether an image is able to pull correctly in an image mode update.

For more information, see [About node status during updates](../machine_configuration/index.xml#checking-mco-node-status_machine-config-overview).

Boot image management for control plane nodes is now supported (Technology Preview)
Updating boot images is now supported as a Technology Preview feature for VMware vSphere clusters. This feature allows you to configure your cluster to update the node boot image whenever you update your cluster. Previously, updating boot images was supported for worker nodes. For more information, see [Boot image management](../machine_configuration/mco-update-boot-images.xml#mco-update-boot-images).

Overriding storage or partition setup (Technology preview)
You can now use a `MachineConfig` object to change the installed disk partition schema, file systems, and RAID configurations for new nodes. Previously, for security reasons, you were blocked from changing these configurations from what was established during the cluster installation. For more information, see "Overriding storage and partition setup".

## Machine management

Creating Google Cloud Spot VMs by using compute machine sets
With this release, OpenShift Container Platform supports deploying Machine API compute machines on Spot VMs in Google Cloud clusters. Google Cloud recommends using Spot VMs over their predecessor, preemptible VMs, because they include new features that preemptible VMs do not support.

For more information, see [Machine sets that deploy machines as Spot VMs](../machine_management/creating_machinesets/creating-machineset-gcp.xml#machineset-non-guaranteed-instance_creating-machineset-gcp).

Additional control plane machine set failure domain options for Azure
This release includes additional configuration options for control plane machine set failure domains on Microsoft Azure.

For more information, see [Sample Azure failure domain configuration](../machine_management/control_plane_machine_management/cpmso_provider_configurations/cpmso-config-options-azure.xml#cpmso-yaml-failure-domain-azure_cpmso-config-options-azure).

Configuration of throughput for Amazon Web Services gp3 volumes on EBS devices
This release includes support for configuring the maximum throughput for gp3 drives on EBS devices for clusters installed on Amazon Web Services (AWS).

For more information, see [Configuring storage throughput for gp3 drives (Machine API)](../machine_management/creating_machinesets/creating-machineset-aws.xml#machineset-creating-gp3-throughput_creating-machineset-aws) and [Configuring storage throughput for gp3 drives (Cluster API)](../machine_management/cluster_api_machine_management/cluster_api_provider_configurations/cluster-api-config-options-aws.xml#machine-feature-aws-throughput-capi_cluster-api-config-options-aws).

In OpenShift Container Platform version 4.21.1 and later, this feature also works with [control plane machine sets](../machine_management/control_plane_machine_management/cpmso_provider_configurations/cpmso-supported-features-aws.xml#machineset-creating-gp3-throughput_cpmso-supported-features-aws).

Bare-metal nodes on VMware vSphere clusters (Technology Preview)
You can now add bare-metal compute machines to an existing OpenShift Container Platform cluster on vSphere. This capability enables you to migrate workloads to physical hardware without reinstalling the cluster. For instructions on adding these machines, see [Adding bare-metal compute machines to a vSphere cluster](../machine_management/user_infra/adding-bare-metal-compute-vsphere-user-infra.xml#adding-bare-metal-compute-vsphere-user-infra).

## Monitoring

> [!NOTE]
> The monitoring stack documentation is now available as a separate documentation set. The 4.17 monitoring release notes are available at [Release notes for OpenShift monitoring](https://docs.redhat.com/en/documentation/monitoring_stack_for_red_hat_openshift/4.17/html-single/release_notes_for_openshift_monitoring).

## Networking

MetalLB Operator status reporting
You can now use enhanced MetalLB Operator reporting features to view real-time operational data for IP address allocation and Border Gateway Protocol (BGP) connectivity. Previously, viewing this information required manual log inspection across multiple controllers. With this release, you can monitor your network health and resolve connectivity issues directly through the following custom resources:

- `IPAddressPool`: Monitor cluster-wide IP address allocation through the `status` field to track usage and prevent address exhaustion.

- `ServiceBGPStatus`: Verify which service IP addresses are announced to specific BGP peers to ensure correct route advertisements.

- `BGPSessionStatus`: Check the real-time state of BGP and Bidirectional Forwarding Detection sessions to quickly identify connectivity drops.

  For more information, see [Monitoring MetalLB configuration status](../networking/ingress_load_balancing/metallb/monitoring-metallb-status.xml).

Applying unassisted holdover for boundary clocks and time synchronous clocks
OpenShift Container Platform 4.20 introduced unassisted holdover for boundary clocks and time synchronous clocks as a Technology Preview feature. This feature is now Generally Available (GA).

For more information, see [Applying unassisted holdover for boundary clocks and time slave clocks](../networking/advanced_networking/ptp/configuring-ptp.xml).

SR-IOV Operator supports ARM architecture
The Single Root I/O Virtualization (SR-IOV) Operator can now communicate with ARM hardware. You can now complete tasks such as configure network cards that are already plugged into an ARM server and use these cards in your applications. For instructions on how to search for ARM hardware that the SR-IOV Operator supports, see [About Single Root I/O Virtualization (SR-IOV) hardware networks](../networking/hardware_networks/about-sriov.xml).

Support for Red Hat OpenShift Service Mesh version 3.2
OpenShift Container Platform 4.17 updates Service Mesh to version 3.2. This version update incorporates essential CVE fixes and ensures that your OpenShift Container Platform instances receive the latest fixes, features, and enhancements. See the [Service Mesh 3.2 release notes](https://docs.redhat.com/en/documentation/red_hat_openshift_service_mesh/3.2/html/release_notes/ossm-release-notes) for more information.

PTP Operator introduces GNSS-to-NTP failover for high-precision timing
With this release, the PTP Operator introduces an active GNSS-to-NTP failover configuration to ensure time synchronization continuity in environments requiring extremely high time accuracy.

When the primary Global Navigation Satellite System (GNSS) signal is lost or compromised, for example because of satellite jamming, the system automatically fails over to Network Time Protocol (NTP) to maintain time accuracy. When the GNSS signal is restored, the system automatically recovers back to using GNSS as the primary time source.

This feature is particularly important in telco environments that require high precision time synchronization with built-in redundancy. To enable GNSS to NTP failover, you configure the `PtpConfig` resource with the `ntpfailover` plugin enabled and configure both `chronyd` and `ts2phc` settings.

For more information, see [Configuring GNSS failover to NTP for time synchronization continuity](../networking/advanced_networking/ptp/configuring-ptp.xml#cnf-configuring-gnss-ntp-failover_configuring-ptp).

Network policies for additional namespaces
With this release, OpenShift Container Platform continues to deploy Kubernetes network policies to additional system namespaces to control ingress and egress traffic. It is anticipated that future releases might include network policies for additional system namespaces and Red Hat Operators.

Ingress network flow analysis with the commatrix plugin
With this release, you can use the `commatrix` plugin to generate ingress network flow data from your cluster. You can also use the plugin to identify any differences between open ports on the host and expected ingress flows for your environment.

For more information, see [Ingress network flow analysis with the commatrix plugin](../installing/install_config/configuring-firewall.xml#network-commatrix-plugin-intro_configuring-firewall)

Configure the dnsRecordsType parameter (Technology preview)
During cluster installation, you can specify the `dnsRecordsType` parameter in the `install-config.yaml` file to set if the internal DNS service or an external source provides the necessary records for `api`, `api-int`, and `ingress` DNS records. For more information about DNS requirements, see [User-provisioned DNS requirements](../installing/installing_bare_metal/upi/installing-bare-metal.xml#installation-dns-user-infra_installing-bare-metal).

## Nodes

Allocating specific GPUs to pods (DRA) is now generally available
Attribute-Based GPU Allocation, which allows pods to request GPUs based on specific device attributes by using a Dynamic Resource Allocation (DRA) driver, is now generally available. For more information, see [Allocating GPUs to Pods](../nodes/pods/nodes-pods-allocate-dra.xml#nodes-pods-allocate-dra).

The default `openshift` cluster image policy is now generally available
The default `openshift` cluster image policy is now generally available and active by default. For more information, see [Manage secure signatures with sigstore](../nodes/nodes-sigstore-using.xml#nodes-sigstore-using).

If your OpenShift Container Platform 4.20 or earlier cluster has a cluster image policy named `openshift`, the upgrade to OpenShift Container Platform marks the cluster as not updatable (`Upgradeable=False`) because of this default `openshift` cluster image policy. You must remove your `openshift` cluster image policy to clear the `Upgradeable=False` condition and proceed with the update. You can optionally create your own cluster image policy with a different name before removing your `openshift` cluster image policy.

Support for sigstore BYOPKI is now generally available
Support for using a certificate from your own public key infrastructure as a Sigstore root of trust is now generally available. For more information, see [Manage secure signatures with sigstore](../nodes/nodes-sigstore-using.xml#nodes-sigstore-using).

Automatically calculate and apply CPU and memory resources for system components
OpenShift Container Platform now automatically calculates and reserves a portion of the CPU and memory resources for use by the underlying node and system components. Previously, you needed to enable the feature by creating a `KubeletConfig` custom resource (CR) with the `autoSizingReserved: true` parameter. For clusters updated to OpenShift Container Platform 4.21, you can enable the feature by deleting the `50-worker-auto-sizing-disabled` machine config. After you delete the machine config, the nodes reboot with the new resource settings. If you manually configured system reserved CPU or memory resources, these settings remain upon update and do not change. For more information on this new feature, see [Automatically allocating resources for nodes](../nodes/nodes/nodes-nodes-resources-configuring.xml#nodes-nodes-resources-configuring-auto_nodes-nodes-resources-configuring).

Linux PSI monitoring can now be enabled
You can now enable Linux Pressure Stall Information (PSI) monitoring, which makes PSI metrics for CPU, memory, and I/O available for your cluster, by using a `MachineConfig` object. For more information, see [Enabling Pressure Stall Information (PSI) monitoring](../nodes/nodes/nodes-nodes-managing.xml#nodes-nodes-psi-enable_nodes-nodes-managing).

## OpenShift CLI (oc)

Signature mirroring enabled by default for oc-mirror v2
With this update, the oc-mirror v2 plugin mirrors image signatures by default. This enhancement ensures that image integrity is automatically preserved during the mirroring process without requiring additional configuration. If your environment does not require signature validation, you can manually disable this feature by using the `--remove-signatures` command-line flag. For more information, see [Disabling signature mirroring for oc-mirror plugin v2](../disconnected/about-installing-oc-mirror-v2.xml#oc-mirror-signature-mirroring_about-installing-oc-mirror-v2).

## Operator development

Supported Operator base images
With this release, the following base images for Operator projects are updated for compatibility with OpenShift Container Platform 4.17. The runtime functionality and configuration APIs for these base images are supported for bug fixes and for addressing CVEs.

- The base image for Ansible-based Operator projects

- The base image for Helm-based Operator projects

For more information, see [Updating the base image for existing Ansible- or Helm-based Operator projects for OpenShift Container Platform 4.19 and later](https://access.redhat.com/node/7123119) (Red Hat Knowledgebase).

## Postinstallation configuration

Enabling hardware metrics monitoring on bare-metal clusters (Technology Preview)
With this update, you can enable your cluster to collect hardware metrics from the Redfish-compatible baseboard management controllers of your bare-metal nodes. Metrics include temperature, power consumption, fan status, and drive health. You enable this Technology Preview feature by enabling the Ironic Prometheus Exporter in your cluster as a postinstallation task.

For more information, see [Hardware metrics in the Monitoring stack](../installing/installing_bare_metal/bare-metal-postinstallation-configuration.xml#bm-about-ipe_bare-metal-postinstallation-configuration).

## Scalability and performance

Pod-level IRQ affinity introduces housekeeping mode
For latency-sensitive workloads, you can now configure the `irq-load-balancing.crio.io` pod annotation to use `housekeeping` mode. This mode enables a subset of pinned CPUs to handle system interrupts while isolating the remaining pinned CPUs for latency-sensitive workloads. This reduces the overall CPU footprint by eliminating the need for dedicated housekeeping CPUs for IRQ handling. When you configure `housekeeping` mode, the first pinned CPU and its thread siblings handle interrupts for the system.

For more information, see [Configuring interrupt processing for individual pods](../scalability_and_performance/cnf-provisioning-low-latency-workloads.xml#cnf-disabling-interrupt-processing-for-individual-pods_cnf-provisioning-low-latency).

## Storage

Volume Attributes Classes is generally available
Volume Attributes Classes provide a way for administrators to describe "classes" of storage they offer. Different classes might correspond to different quality-of-service levels. Volume Attributes Classes was introduced in OpenShift Container Platform 4.19, and is now generally available in 4.21.

Volume Attributes Classes is available only with AWS Elastic Block Storage (EBS) and Google Cloud Platform (GCP) persistent disk (PD) Container Storage Interface (CSI).

You can apply a Volume Attributes Classes to a persistent volume claim (PVC). If a new Volume Attributes Class becomes available in the cluster, you can update the PVC with the new Volume Attributes Classes if needed.

Volume Attributes Classes have parameters that describe volumes belonging to them. If a parameter is omitted, the default is used at volume provisioning. If a user applies the PVC with a different Volume Attributes Class with omitted parameters, the default value of the parameters might be used depending on the CSI driver implementation. For more information, see the related CSI driver documentation.

For more information, see [Volume Attributes Classes](../storage/understanding-persistent-storage.xml#storage-persistent-storage-pvc-volumeattributesclass_understanding-persistent-storage).

Azure File CSI supporting snapshots feature is generally available
A snapshot represents the state of the storage volume in a cluster at a particular point in time. Volume snapshots can be used to provision a new volume.

OpenShift Container Platform 4.17 introduced volume snapshot support for the Microsoft Azure File Container Storage Interface (CSI) Driver Operator as a Technology Preview feature. In 4.21, this feature is generally available. Also, Azure File snapshots now supports Network File System (NFS) in addition to Server Message Block (SMB).

For more information, see [CSI drivers supported by OpenShift Container Platform](../storage/container_storage_interface/persistent-storage-csi.xml#csi-drivers-supported_persistent-storage-csi) and [CSI volume snapshots](../storage/container_storage_interface/persistent-storage-csi-snapshots.xml).

Azure File CSI supporting volume cloning feature is generally available
Volume cloning duplicates an existing persistent volume (PV) to help protect against data loss in OpenShift Container Platform. You can also use a volume clone just as you would use any standard volume.

OpenShift Container Platform 4.16 introduced volume cloning for the Microsoft Azure File Container Storage Interface (CSI) Driver Operator as a Technology Preview feature. In 4.21, this feature is generally available. Also, Azure File cloning now supports Network File System (NFS) in addition to Server Message Block (SMB).

For more information, see [Azure File CSI Driver Operator](../storage/container_storage_interface/persistent-storage-csi-azure-file.xml) and [CSI volume cloning](../storage/container_storage_interface/persistent-storage-csi-cloning.xml).

oVirt CSI Driver Operator is removed from OpenShift Container Platform 4.21
Red Hat Virtualization (RHV) as a host platform for OpenShift Container Platform was deprecated in version 4.14 and is no longer supported. In OpenShift Container Platform 4.21, the oVirt CSI Driver Operator is removed.

CIFS/SMB CSI Driver Operator supports IBM Power
In OpenShift Container Platform 4.21, the CIFS/SMB CSI Driver Operator supports IBM Power (ppc64le).

For more information, see [CIFS/SMB CSI Driver Operator](../storage/container_storage_interface/persistent-storage-csi-smb-cifs.xml).

Introduction of new field to track the status of volume resize attempts
OpenShift Container Platform 4.19 introduced resizing recovery that stops the expansion controller from indefinitely attempting to expand a volume to an unsupported size request. This feature allows you to recover and provide another smaller resize value for the persistent volume claim (PVC). The new value must be larger than the original volume size.

OpenShift Container Platform 4.21 introduces the `pvc.Status.AllocatedResourceStatus` field, which shows the status of volume resize attempts. If a user changes the size of their PVCs, this new field allows resource quota to be tracked accurately.

For more information about resizing volumes, see [Expanding persistent volumes](../storage/expanding-persistent-volumes.xml).

For more information about recovering when resizing volumes, see [Recovering from failure when expanding volumes](../storage/expanding-persistent-volumes.xml#expanding-recovering-from-failure_expanding-persistent-volumes).

Mutable CSI node allocatable property (Technical Preview)
This feature allows for dynamically updating the maximum number of storage volumes a node can handle. Without this feature, volume limits are essentially immutable when a node first joins the cluster. If the environment changes—for example, if you attach a new network interface (ENI) that shares a hardware "slot" with your storage—OpenShift Container Platform does not recognize it has fewer slots available for disks, leading to pods becoming stuck.

This feature is only supported on AWS Elastic Block Storage (EBS).

Mutable CSI node allocatable property is supported in OpenShift Container Platform 4.21 as a Technical Preview feature. To enable this feature, you need to enable Feature Gates.

For more information about enabling Technical Preview features, see [Feature Gates](../nodes/clusters/nodes-cluster-enabling-features.xml).

Reducing permissions while using the GCP PD CSI Driver Operator is generally available
The default installation allows the Google Cloud Platform (GCP) persistent disk (PD) Container Storage Interface (CSI) Driver to impersonate any service account in the Google Cloud project. You can reduce the scope of permissions granted to the GCP PD CSI Driver service account in your Google Cloud project to only the required node service accounts.

For more information about this feature, see [Reducing permissions while using the GCP PD CSI Driver Operator](../storage/container_storage_interface/persistent-storage-csi-gcp-pd.xml#persistent-storage-csi-gcp-pd-reduce-permissions_persistent-storage-csi-gcp-pd).

Volume group snapshots API updated (Technical Preview)
The API for the Container Storage Interface (CSI) volume group snapshot feature is updated from `v1beta1` to `v1beta2`.

This feature is supported at the Technical Preview level.

For more information, see [CSI volume group snapshots](../storage/container_storage_interface/persistent-storage-csi-group-snapshots.xml).

Updated release of the Secrets Store CSI Driver Operator
The Secrets Store CSI Driver Operator version v4.21 is now based on the upstream version v1.5.4 release of secrets-store-csi-driver.

## Web console

OLM v1 software catalog in the web console (Technology Preview)
With this update, you can preview the Operator Lifecycle Manager (OLM) v1 software catalog in the web console. Select **Ecosystem** → **Software Catalog** → **Operators** to preview this feature. To see the OLM (Classic) software catalog, click the **Enable OLM v1 (Tech Preview)** toggle.

# Notable technical changes

You can review the list of technical changes for OpenShift Container Platform 4.17 to see if any of the changes affect your clusters or environments.

VMware vSphere 7 and VMware Cloud Foundation 4 end of general support
Broadcom has ended general support for VMware vSphere 7 and VMware Cloud Foundation (VCF) 4. If your existing OpenShift Container Platform cluster is running on either of these platforms, you must plan to migrate or upgrade your VMware infrastructure to a supported version. OpenShift Container Platform supports installation on vSphere 8 Update 1 or later, or VCF 5 or later.

Bare Metal Operator has read-only root filesystem by default
As of this update, the Bare Metal Operator has the `readOnlyRootFilesystem` security context setting enabled to meet common hardening recommendations.

MachineSets advertise node architecture for autoscaling
With this update, MachineSets advertise the architecture of their nodes, which allows the autoscaler to intelligently scale MachineSets in multi-architecture environments.

Dynamic Resource Allocation plugin is disabled in the NUMA-aware scheduler
With this update, the Dynamic Resource Allocation (DRA) is disabled so that the secondary scheduler, managed by `numaresources` operator, does not need to handle DRA resources. The Kubernetes project has recently enabled DRA by default, setting specific expectations on the scheduler-plugins project to support watching DRA resources. As a result, the OpenShift topology-aware scheduler (TAS) disables DRA plugin in its profile, and therefore ignores DRA-related custom resources (CRs) when making scheduling decisions.

# Deprecated and removed features

You can plan your cluster maintenance and upgrades effectively based on the features that are deprecated or removed in OpenShift Container Platform.

Review the following tables to identify features that are deprecated or removed in OpenShift Container Platform 4.17.

## Images deprecated and removed features

| Feature                  | 4.19       | 4.20       | 4.21       |
|--------------------------|------------|------------|------------|
| Cluster Samples Operator | Deprecated | Deprecated | Deprecated |

Images deprecated and removed tracker

## Installation deprecated and removed features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| `--cloud` parameter for `oc adm release extract` | Deprecated | Deprecated | Deprecated |
| CoreDNS wildcard queries for the `cluster.local` domain | Deprecated | Deprecated | Deprecated |
| `compute.platform.openstack.rootVolume.type` for RHOSP | Deprecated | Deprecated | Deprecated |
| `controlPlane.platform.openstack.rootVolume.type` for RHOSP | Deprecated | Deprecated | Deprecated |
| `ingressVIP` and `apiVIP` settings in the `install-config.yaml` file for installer-provisioned infrastructure clusters | Deprecated | Deprecated | Deprecated |
| Package-based RHEL compute machines | Removed | Removed | Removed |
| `platform.aws.preserveBootstrapIgnition` parameter for Amazon Web Services (AWS) | Deprecated | Deprecated | Deprecated |
| Installing a cluster on AWS with compute nodes in AWS Outposts | Deprecated | Deprecated | Deprecated |
| Deploying managed clusters using `SiteConfig` and the GitOps ZTP workflow | Deprecated | Deprecated | Removed |
| Installing a cluster using Fujitsu iRMC drivers on bare-metal machines | General Availability | General Availability | Deprecated |

Installation deprecated and removed tracker

## Machine Management deprecated and removed features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Confidential Computing with AMD Secure Encrypted Virtualization for Google Cloud | General Availability | Deprecated | Deprecated |
| Managing bare-metal machines using Fujitsu iRMC drivers | General Availability | General Availability | Deprecated |

Machine management deprecated and removed tracker

## Networking deprecated and removed features

| Feature  | 4.19       | 4.20       | 4.21       |
|----------|------------|------------|------------|
| iptables | Deprecated | Deprecated | Deprecated |

Networking deprecated and removed tracker

## Node deprecated and removed features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| `ImageContentSourcePolicy` (ICSP) objects | Deprecated | Deprecated | Deprecated |
| Kubernetes topology label `failure-domain.beta.kubernetes.io/zone` | Deprecated | Deprecated | Deprecated |
| Kubernetes topology label `failure-domain.beta.kubernetes.io/region` | Deprecated | Deprecated | Deprecated |
| cgroup v1 | Removed | Removed | Removed |

Node deprecated and removed tracker

## OpenShift CLI (oc) deprecated and removed features

| Feature              | 4.19                 | 4.20       | 4.21       |
|----------------------|----------------------|------------|------------|
| oc-mirror plugin v1  | Deprecated           | Deprecated | Deprecated |
| Docker v2 registries | General Availability | Deprecated | Deprecated |

OpenShift CLI (oc) deprecated and removed tracker

## Operator lifecycle and development deprecated and removed features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Operator SDK | Removed | Removed | Removed |
| Scaffolding tools for Ansible-based Operator projects | Removed | Removed | Removed |
| Scaffolding tools for Helm-based Operator projects | Removed | Removed | Removed |
| Scaffolding tools for Go-based Operator projects | Removed | Removed | Removed |
| Scaffolding tools for Hybrid Helm-based Operator projects | Removed | Removed | Removed |
| Scaffolding tools for Java-based Operator projects | Removed | Removed | Removed |
| SQLite database format for Operator catalogs | Deprecated | Deprecated | Deprecated |

Operator lifecycle and development deprecated and removed tracker

## Storage deprecated and removed features

| Feature                              | 4.19    | 4.20    | 4.21    |
|--------------------------------------|---------|---------|---------|
| Shared Resources CSI Driver Operator | Removed | Removed | Removed |

Storage deprecated and removed tracker

## Web console deprecated and removed features

| Feature                                | 4.19       | 4.20       | 4.21       |
|----------------------------------------|------------|------------|------------|
| `useModal` hook for dynamic plugin SDK | Deprecated | Deprecated | Deprecated |
| Patternfly 4                           | Removed    | Removed    | Removed    |

Web console deprecated and removed tracker

## Workloads deprecated and removed features

| Feature                    | 4.19       | 4.20       | 4.21       |
|----------------------------|------------|------------|------------|
| `DeploymentConfig` objects | Deprecated | Deprecated | Deprecated |

Workloads deprecated and removed tracker

# Deprecated features

This section includes deprecated features for OpenShift Container Platform 4.17.

Deprecation of Fujitsu Integrated Remote Management Controller (iRMC) driver for bare-metal machines
As of OpenShift Container Platform 4.21, support for the Fujitsu iRMC baseboard management controller (BMC) driver has been deprecated and will be removed in a future release. If a `BareMetalHost` resource contains a BMC address with `irmc://` as its URI scheme, the resource must be updated to use another BMC scheme, such as `redfish://` or `ipmi://`. Once support for this driver is removed, hosts that use `irmc://` URI schemes will become unmanageable.

For information about updating the `BareMetalHost` resource, see [Editing a BareMetalHost resource](../installing/installing_bare_metal/bare-metal-postinstallation-configuration.xml#bmo-editing-a-baremetalhost-resource_bare-metal-postinstallation-configuration).

# Removed features

This section includes removed features for OpenShift Container Platform 4.17.

Swap memory support has been removed
The ability to configure swap memory is no longer available in OpenShift Container Platform because using swap memory can prevent a node from properly safeguarding itself from failures.

# Fixed issues

You can review the list of issues resolved for OpenShift Container Platform 4.17 to see if any of the issues affect your clusters or environments are fixed.

## Installer

- Before this update, the vSphere platform configuration lacked a validation check to prevent the simultaneous definition of both a custom virtual machine template and a `clusterOSImage` parameter. As a consequence, users could provide both parameters in the installation configuration, leading to ambiguity and potential deployment failures. With this release, the vSphere validation logic has been updated to ensure that template and `clusterOSImage` parameters are treated as mutually exclusive, returning a specific error message if both fields are populated. ([OCPBUGS-63584](https://issues.redhat.com/browse/OCPBUGS-63584))

- Before this update, a race condition occurred when multiple reconciliation loops or concurrent processes attempted to add a virtual machine (VM) to a vSphere Host Group simultaneously due to the provider lacking a check to see if the VM was already a member. Consequently, the vSphere API could return errors during the cluster reconfiguration task, leading to reconciliation failures and preventing the VM from being correctly associated with its designated zone or host group. With this release, the zonal logic has been updated to verify the VM’s membership within the target host group before initiating a reconfiguration task, ensuring the operation is only performed if the VM is not already present. ([OCPBUGS-60765](https://issues.redhat.com/browse/OCPBUGS-60765))

## Kube Controller Manager

- Before this update, `relatedObjects` in the `ClusterOperator` Custom Resource object omitted the `ClusterRoleBinding` object, resulting in incomplete debugging information. With this release, the related objects for `ClusterOperator` are expanded to include `ClusterRoleBinding`. As a result, the `kube-controller-manager` `ClusterRoleBinding` is included in the `ClusterOperator` output. ([OCPBUGS-65502](https://issues.redhat.com/browse/OCPBUGS-65502))

## Kube Scheduler

- Before this update, the `ClusterOperator` object failed to reference `ClusterRoleBinding` in the `relatedObjects` array, and caused the `Kube-scheduler` `ClusterRoleBinding` to be omitted in the `ClusterOperator` output. As a consequence, debugging difficulties occurred. With this release, the `ClusterRoleBinding` for the `kube-scheduler` Operator is added to the `ClusterOperator` `relatedObjects`. ([OCPBUGS-65503](https://issues.redhat.com/browse/OCPBUGS-65503))

## Networking

- Before this update, an incorrect private key containing certificate data caused HAProxy reload failure in OpenShift Container Platform 4.14. As a consequence, incorrect certificate configuration caused HAProxy router pods to fail reloads, which led to a partial outage. With this release, `haproxy` now validates certificates. As a result, router reload failures with invalid certificates are prevented. ([OCPBUGS-49769](https://issues.redhat.com/browse/OCPBUGS-49769))

- To maintain compatibility with Kubernetes 1.34, CoreDNS has been updated to version 1.13.1. This update resolves intermittent DNS resolution issues reported in previous versions and includes upstream performance fixes and security patches.

## Clock state metrics degrade correctly after upstream clock loss

- Previously, when the upstream clock connection was lost and the clock entered the `unlocked` state, the `ptp4l` and `ts2phc` clock state metrics did not degrade as expected. This behavior caused inconsistent time synchronization state reporting. This issue has been fixed. When the upstream clock connection is lost, the `ptp4l` and `ts2phc` clock state metrics now degrade correctly, providing consistent time synchronization state reporting.

## Node Tuning Operator

- Before this update, the Performance Profile Creator tool failed to analyze a `must-gather` archive if the archive contained a custom namespace directory ending with the suffix `nodes`. With this release, the PPC now correctly excludes the `namespaces` directory when processing the must-gather data to create a suggested `PerformanceProfile`. ([OCPBUGS-60218](https://issues.redhat.com/browse/OCPBUGS-60218))

## OpenShift API Server

- Before this update, there was an incorrect error field path for `hostUsers` when validating a security context constraint. It was shown as `.spec.securityContext.hostUsers`, but `hostUsers` is not in the security context. With this release, the error field path is now `.spec.hostUsers`. ([OCPBUGS-65727](https://issues.redhat.com/browse/OCPBUGS-65727))

# Technology Preview features status

You can determine if a new feature in OpenShift Container Platform4.17 is currently in Technology Preview before deciding to install the feature. These experimental features are not intended for production use.

Note the following scope of support on the Red Hat Customer Portal for these features:

[Technology Preview Features Support Scope](https://access.redhat.com/support/offerings/techpreview)

In the following tables, features are marked with the following statuses:

- *Not Available*

- *Technology Preview*

- *General Availability*

- *Deprecated*

- *Removed*

## Authentication and authorization Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Pod security admission restricted enforcement | Technology Preview | Technology Preview | Technology Preview |
| Direct authentication with an external OIDC identity provider | Technology Preview | General Availability | General Availability |
| KMS Plugin | Not Available | Not Available | Technology Preview |

Authentication and authorization Technology Preview tracker

## Edge computing Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Accelerated provisioning of GitOps ZTP | Technology Preview | Technology Preview | Technology Preview |
| Enabling disk encryption with TPM and PCR protection | Technology Preview | Technology Preview | Technology Preview |
| Configuring a local arbiter node | Technology Preview | General Availability | General Availability |
| Configuring a two-node OpenShift Container Platform cluster with fencing | Not Available | Technology Preview | Technology Preview |

Edge computing Technology Preview tracker

## Extensions Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Operator Lifecycle Manager (OLM) v1 | General Availability | General Availability | General Availablity |
| OLM v1 runtime validation of container images using sigstore signatures | Technology Preview | Technology Preview | Technology Preview |
| OLM v1 permissions preflight check for cluster extensions | Technology Preview | Technology Preview | Technology Preview |
| OLM v1 deploying a cluster extension in a specified namespace | Technology Preview | Technology Preview | Technology Preview |
| OLM v1 deploying a cluster extension that uses webhooks | Not Available | Technology Preview | General Availability |
| OLM v1 software catalog | Not Available | Not Available | Technology Preview |

Extensions Technology Preview tracker

## Installation Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Adding kernel modules to nodes with kvc | Technology Preview | Technology Preview | Technology Preview |
| Enabling NIC partitioning for SR-IOV devices | General Availability | General Availability | General Availability |
| User-defined labels and tags for Google Cloud | General Availability | General Availability | General Availability |
| Installing a cluster on Alibaba Cloud by using Assisted Installer | Technology Preview | Technology Preview | Technology Preview |
| Installing a cluster on Microsoft Azure with confidential VMs | General Availability | General Availability | General Availability |
| Dedicated disk for etcd on Microsoft Azure | Not Available | Technology Preview | Technology Preview |
| Mount shared entitlements in BuildConfigs in RHEL | Technology Preview | Technology Preview | Technology Preview |
| OpenShift zones support for vSphere host groups | Technology Preview | Technology Preview | Technology Preview |
| Selectable Cluster Inventory | Technology Preview | Technology Preview | Technology Preview |
| Installing a cluster on Google Cloud using the Cluster API implementation | General Availability | General Availability | General Availability |
| Enabling a user-provisioned DNS on Google Cloud | Technology Preview | Technology Preview | General Availability |
| Enabling a user-provisioned DNS on Microsoft Azure | Not Available | Not Available | Technology Preview |
| Enabling a user-provisioned DNS on Amazon Web Services (AWS) | Not Available | Not Available | Technology Preview |
| Installing a cluster using Google Cloud private and restricted API endpoints | Not Available | Not Available | General Availability |
| Installing a cluster on VMware vSphere with multiple network interface controllers | Technology Preview | General Availability | General Availability |
| Using bare metal as a service | Technology Preview | Technology Preview | Technology Preview |
| Running firmware upgrades for hosts in deployed bare metal clusters | Technology Preview | Technology Preview | General Availability |
| Changing the CVO log level | Not Available | Technology Preview | Technology Preview |

Installation Technology Preview tracker

## Machine Config Operator Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Boot image management for Azure and vSphere | Not available | Technology Preview | General Availability |
| Boot image management for control plane nodes | Not available | Not available | Technology Preview |
| image mode for OpenShift status reporting improvements | Not available | Not available | Technology Preview |
| Overriding storage or partition setup | Not available | Not available | Technology Preview |

Machine Config Operator Technology Preview tracker

## Machine management Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Managing machines with the Cluster API for Amazon Web Services | Technology Preview | Technology Preview | Technology Preview |
| Managing machines with the Cluster API for Google Cloud | Technology Preview | Technology Preview | Technology Preview |
| Managing machines with the Cluster API for IBM Power® Virtual Server | Technology Preview | Technology Preview | Technology Preview |
| Managing machines with the Cluster API for Microsoft Azure | Technology Preview | Technology Preview | Technology Preview |
| Managing machines with the Cluster API for RHOSP | Technology Preview | Technology Preview | Technology Preview |
| Managing machines with the Cluster API for VMware vSphere | Technology Preview | Technology Preview | Technology Preview |
| Managing machines with the Cluster API for bare metal | Technology Preview | Technology Preview | Technology Preview |
| Cloud controller manager for IBM Power® Virtual Server | Technology Preview | Technology Preview | Technology Preview |
| Adding multiple subnets to an existing VMware vSphere cluster by using compute machine sets | Technology Preview | Technology Preview | Technology Preview |
| Configuring Trusted Launch for Microsoft Azure virtual machines by using machine sets | General Availability | General Availability | General Availability |
| Configuring Azure confidential virtual machines by using machine sets | General Availability | General Availability | General Availability |
| Bare-metal nodes on VMware vSphere clusters | Not Available | Not Available | Technology Preview |

Machine management Technology Preview tracker

## Multi-Architecture Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| `kdump` on `arm64` architecture | Technology Preview | General Availability | General Availability |
| `kdump` on `s390x` architecture | Technology Preview | General Availability | General Availability |
| `kdump` on `ppc64le` architecture | Technology Preview | General Availability | General Availability |
| Support for configuring the image stream import mode behavior | Technology Preview | Technology Preview | Technology Preview |

Multi-Architecture Technology Preview tracker

## Networking Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| eBPF manager Operator | Technology Preview | Technology Preview | Technology Preview |
| Advertise using L2 mode the MetalLB service from a subset of nodes, using a specific pool of IP addresses | Technology Preview | Technology Preview | Technology Preview |
| Updating the interface-specific safe sysctls list | Technology Preview | Technology Preview | Technology Preview |
| Egress service custom resource | Technology Preview | Technology Preview | Technology Preview |
| VRF specification in `BGPPeer` custom resource | Technology Preview | Technology Preview | Technology Preview |
| VRF specification in `NodeNetworkConfigurationPolicy` custom resource | General Availability | General Availability | General Availability |
| Host network settings for SR-IOV VFs | General Availability | General Availability | General Availability |
| Integration of MetalLB and FRR-K8s | General Availability | General Availability | General Availability |
| Automatic leap seconds handling for PTP grandmaster clocks | General Availability | General Availability | General Availability |
| PTP events REST API v2 | General Availability | General Availability | General Availability |
| OVN-Kubernetes customized `br-ex` bridge on bare metal | General Availability | General Availability | General Availability |
| OVN-Kubernetes customized `br-ex` bridge on vSphere and RHOSP | Technology Preview | Technology Preview | Technology Preview |
| Live migration to OVN-Kubernetes from OpenShift Container Platform SDN | Not Available | Not Available | Not Available |
| User-defined network segmentation | General Availability | General Availability | General Availability |
| Dynamic configuration manager | Technology Preview | Technology Preview | Technology Preview |
| SR-IOV Network Operator support for Intel C741 Emmitsburg Chipset | Technology Preview | Technology Preview | Technology Preview |
| SR-IOV Network Operator support on ARM architecture | General Availability | General Availability | General Availability |
| Gateway API and Istio for Ingress management | General Availability | General Availability | General Availability |
| Dual-port NIC for PTP ordinary clock | General Availability | General Availability | General Availability |
| DPU Operator | Technology Preview | Technology Preview | Technology Preview |
| Fast IPAM for the Whereabouts IPAM CNI plugin | Technology Preview | Technology Preview | Technology Preview |
| Unnumbered BGP peering | Technology Preview | General Availability | General Availability |
| Load balancing across the aggregated bonded interface with xmitHashPolicy | Not Available | Technology Preview | Technology Preview |
| PF Status Relay Operator for high availability with SR-IOV networks | Not Available | Technology Preview | Technology Preview |
| Preconfigured user-defined network end points using MTV | Not Available | Technology Preview | Technology Preview |
| Unassisted holdover for PTP devices | Not Available | Technology Preview | General Availability |

Networking Technology Preview tracker

## Node Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| `MaxUnavailableStatefulSet` featureset | Technology Preview | Technology Preview | Technology Preview |
| sigstore support | Technology Preview | General Availability | General Availability |
| Default sigstore `openshift` cluster image policy | Technology Preview | Technology Preview | General Availability |
| Linux user namespace support | Technology Preview | General Availability | General Availability |
| Attribute-Based GPU Allocation | Not Available | Technology Preview | General Availability |

Nodes Technology Preview tracker

## OpenShift CLI (oc) Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| oc-mirror plugin v2 | General Availability | General Availability | General Availability |
| oc-mirror plugin v2 enclave support | General Availability | General Availability | General Availability |
| oc-mirror plugin v2 delete functionality | General Availability | General Availability | General Availability |

OpenShift CLI (`oc`) Technology Preview tracker

## Operator lifecycle and development Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Operator Lifecycle Manager (OLM) v1 | General Availability | General Availability | General Availability |
| Scaffolding tools for Hybrid Helm-based Operator projects | Removed | Removed | Removed |
| Scaffolding tools for Java-based Operator projects | Removed | Removed | Removed |

Operator lifecycle and development Technology Preview tracker

## Red Hat OpenStack Platform (RHOSP) Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| RHOSP integration into the Cluster CAPI Operator | Technology Preview | Technology Preview | Technology Preview |
| Hosted control planes on RHOSP 17.1 | Technology Preview | Technology Preview | Technology Preview |

RHOSP Technology Preview tracker

## Scalability and performance Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| factory-precaching-cli tool | Technology Preview | Technology Preview | Technology Preview |
| Hyperthreading-aware CPU manager policy | Technology Preview | Technology Preview | Technology Preview |
| Mount namespace encapsulation | Technology Preview | Technology Preview | Technology Preview |
| Node Observability Operator | Technology Preview | Technology Preview | Technology Preview |
| Increasing the etcd database size | Technology Preview | Technology Preview | Technology Preview |
| Managing etcd size by setting the `eventTTLMinutes` property | Not available | Not available | Technology Preview |
| Using RHACM `PolicyGenerator` resources to manage GitOps ZTP cluster policies | General Availability | General Availability | General Availability |
| Pinned Image Sets | Technology Preview | Technology Preview | Technology Preview |
| Configuring NUMA-aware scheduler replicas and high availability | Not available | General Availability | General Availability |

Scalability and performance Technology Preview tracker

## Storage Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| AWS EFS One Zone volume | Not Available | General Availability | General Availability |
| Automatic device discovery and provisioning with Local Storage Operator | Technology Preview | Technology Preview | Technology Preview |
| Azure File CSI cloning support | Technology Preview | Technology Preview | General Availability |
| Azure File CSI snapshot support | Technology Preview | Technology Preview | General Availability |
| Azure File cross-subscription support | General Availability | General Availability | General Availability |
| Azure Disk performance plus | Not Available | General Availability | General Availability |
| Configuring fsGroupChangePolicy per namespace | Not Available | General Availability | General Availability |
| Shared Resources CSI Driver in OpenShift Builds | Technology Preview | Technology Preview | Technology Preview |
| Secrets Store CSI Driver Operator | General Availability | General Availability | General Availability |
| CIFS/SMB CSI Driver Operator | General Availability | General Availability | General Availability |
| VMware vSphere multiple vCenter support | General Availability | General Availability | General Availability |
| Disabling/enabling storage on vSphere | General Availability | General Availability | General Availability |
| Increasing max number of volumes per node for vSphere | Technology Preview | Technology Preview | Technology Preview |
| RWX/RWO SELinux mount option | Developer Preview | Technology Preview | Technology Preview |
| Migrating CNS Volumes Between Datastores | General Availability | General Availability | General Availability |
| CSI volume group snapshots | Technology Preview | Technology Preview | Technology Preview |
| GCP PD supports C3/N4 instance types and hyperdisk-balanced disks | General Availability | General Availability | General Availability |
| OpenStack Manila support for CSI resize | General Availability | General Availability | General Availability |
| Volume Attribute Classes | Technology Preview | Technology Preview | General Availability |
| Volume populators | Technology Preview | General Availability | General Availability |

Storage Technology Preview tracker

## Web console Technology Preview features

| Feature | 4.19 | 4.20 | 4.21 |
|----|----|----|----|
| Red Hat OpenShift Lightspeed in the OpenShift Container Platform web console | Technology Preview | Technology Preview | Technology Preview |

Web console Technology Preview tracker

# Known issues

You can review the list of known issues in OpenShift Container Platform 4.17 to see if any issues affect your clusters or environments.

- Currently, due to a known issue, the OpenShift Container Platform 4.21 versions of the Cluster Resource Override Operator and the DPU Operator will be available in an upcoming 4.21 maintenance release. ([OCPBUGS-74224](https://issues.redhat.com/browse/OCPBUGS-74224))

- If you mirrored the OpenShift Container Platform release images to the registry of a disconnected environment by using the `oc adm release mirror` command, the release image Sigstore signature is not mirrored with the image.

  This has become an issue in OpenShift Container Platform 4.17, because the `openshift` cluster image policy is now deployed to the cluster by default. This policy causes CRI-O to automatically verify the Sigstore signature when pulling images into a cluster. ([OCPBUGS-70297](https://issues.redhat.com/browse/OCPBUGS-70297))

  With the absence of the Sigstore signature, after updating to OpenShift Container Platform 4.17 on a disconnected environment, future Cluster Version Operator pods might fail to run. You can avoid this problem by installing the oc-mirror plugin v2 and using the `oc mirror` command to mirror the OpenShift Container Platform release image. The oc-mirror plugin v2 mirrors both the release image and its Sigstore signature from your mirror registry to your disconnected environment.

  If you cannot use the oc-mirror plugin v2, you can use the `oc image mirror` command to mirror the Sigstore signature into your mirror registry by using a command similar to the following:

  ``` terminal
  $ oc image mirror "quay.io/openshift-release-dev/ocp-release:${RELEASE_DIGEST}.sig" "${LOCAL_REGISTRY}/${LOCAL_RELEASE_IMAGES_REPOSITORY}:${RELEASE_DIGEST}.sig"
  ```

  where:

  `RELEASE_DIGEST`
  Specifies your digest image with the `:` character replaced by a `-` character. For example: `sha256:884e1ff5effeaa04467fab9725900e7f0ed1daa89a7734644f14783014cebdee` becomes `sha256-884e1ff5effeaa04467fab9725900e7f0ed1daa89a7734644f14783014cebdee.sig`.

  For information on the oc-mirror v2 plugin, see *Mirroring images for a disconnected installation by using the oc-mirror plugin v2*.

- Starting with OpenShift Container Platform 4.17, a decrease exists in the default maximum open files soft limit for containers. As a consequence, end users might experience application failures. To work around this issue, increase the container runtimes (CRI-O) ulimit configuration by using a method of your choice, such as the `ulimit` command. Note that if you upgrade your cluster from OpenShift Container Platform 4.20 to 4.17, the existing maximum open files limit is retained. ([OCPBUGS-62095](https://issues.redhat.com/browse/OCPBUGS-62095))

- Currently, on clusters with SR-IOV network virtual functions configured, a race condition might occur between system services responsible for network device renaming and the TuneD service managed by the Node Tuning Operator. As a consequence, the TuneD profile might become degraded after the node restarts, leading to performance degradation. As a workaround, restart the TuneD pod to restore the profile state. ([OCPBUGS-41934](https://issues.redhat.com/browse/OCPBUGS-41934))

- Currently, pods that use a `guaranteed` QoS class and request whole CPUs might not restart automatically after a node reboot or kubelet restart. The issue might occur in nodes configured with a static CPU Manager policy and using the `full-pcpus-only` specification, and when most or all CPUs on the node are already allocated by such workloads. As a workaround, manually delete and re-create the affected pods. ([OCPBUGS-43280](https://issues.redhat.com/browse/OCPBUGS-43280))

- On systems using specific AMD EPYC processors, some low-level system interrupts, for example `AMD-Vi`, might contain CPUs in the CPU mask that overlaps with CPU-pinned workloads. This behavior is because of the hardware design. These specific error-reporting interrupts are generally inactive and there is currently no known performance impact.([OCPBUGS-57787](https://issues.redhat.com/browse/OCPBUGS-57787))

- While Day 2 firmware updates and BIOS attribute reconfiguration for bare-metal hosts are generally available with this release, the Bare Metal Operator (BMO) does not provide a native mechanism to cancel a firmware update request once initiated. If a firmware update or setting change for `HostFirmwareComponents` or `HostFirmwareSettings` resources fails, returns an error, or becomes indefinitely stuck, you can try to recover by using the following steps:

  - Removing the changes to the `HostFirmwareComponents` and `HostFirmwareSettings` resources.

  - Setting the node to `online: false` to trigger a reboot.

  - If the issue persists, deleting the Ironic pod.

  A native abort capability for servicing operations might be planned for a future release.

- There is a known issue with the ability to configure the maximum throughput of gp3 storage volumes in an AWS cluster. This feature does not work with control plane machine sets. There is no workaround for this issue, but it is fixed in 4.21.1. ([OCPBUGS-74478](https://issues.redhat.com/browse/OCPBUGS-74478))

- When installing a private cluster on Google Cloud behind a proxy with user-provisioned DNS, you might encounter installation errors indicating the bootstrap failed to complete or the cluster initialization failed. In both cases, the installation can succeed, resulting in a healthy cluster. As a workaround, install the private cluster on a bastion host that is within the same virtual private cloud (VPC) as the cluster to be deployed. ([OCPBUGS-54901](https://issues.redhat.com/browse/OCPBUGS-54901))

- Currently, the `topo-aware-scheduler` provided by the NUMA Resources Operator (NRO) does not support Kubernetes priority-based preemption. When all NUMA zones on available nodes are fully consumed by lower-priority pods, a high-priority pod with a `PreemptLowerPriority` policy remains in `Pending` state indefinitely instead of preempting the lower-priority pods. As a consequence, workloads that depend on priority-based preemption for scheduling recovery do not function correctly when using the `topo-aware-scheduler`. ([OCPBUGS-77930](https://issues.redhat.com/browse/OCPBUGS-77930))

# Asynchronous errata updates

Security, bug fix, and enhancement updates for OpenShift Container Platform 4.17 are released as asynchronous errata through the Red Hat Network. All OpenShift Container Platform 4.17 errata is [available on the Red Hat Customer Portal](https://access.redhat.com/downloads/content/290/). See the [OpenShift Container Platform Life Cycle](https://access.redhat.com/support/policy/updates/openshift) for more information about asynchronous errata. Red Hat Customer Portal users can enable errata notifications in the account settings for Red Hat Subscription Management (RHSM). When errata notifications are enabled, users are notified through email whenever new errata relevant to their registered systems are released.

> [!NOTE]
> Red Hat Customer Portal user accounts must have systems registered and consuming OpenShift Container Platform entitlements for OpenShift Container Platform errata notification emails to generate.

This section will continue to be updated over time to provide notes on enhancements and bug fixes for future asynchronous errata releases of OpenShift Container Platform 4.17. Versioned asynchronous releases, for example with the form OpenShift Container Platform 4.17.z, will be detailed in subsections. In addition, releases in which the errata text cannot fit in the space provided by the advisory will be detailed in subsections that follow.

> [!IMPORTANT]
> For any OpenShift Container Platform release, always review the instructions on [updating your cluster](../updating/updating_a_cluster/updating-cluster-web-console.xml#updating-cluster-web-console) properly.

## RHSA-2026:102917 - OpenShift Container Platform 4.17.44 bug fix and security update

Issued: 30 November 2026

OpenShift Container Platform release 4.17.44 is now available. The list of fixed bugs that are included in the update is documented in the [RHSA-2026:102917](https://access.redhat.com/errata/RHSA-2026:102917) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:102910](https://access.redhat.com/errata/RHBA-2026:102910) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.44 --pullspecs
```

### Fixed issues

- Before this update, the pod terminal in the console did not show the shell prompt until the browser window was resized. As a consequence, the terminal appeared blank or non-functional until you manually resized the window or toggled fullscreen. With this release, the terminal correctly calculates dimensions and displays the prompt on initial load. As a result, the shell prompt is visible immediately when opening the pod terminal. ([OCPBUGS-100328](https://issues.redhat.com/browse/OCPBUGS-100328))

- Before this update, a security fix for a server-side request forgery (SSRF) vulnerability blocked access to Helm chart repositories, chart archives, and Open Container Initiative (OCI) registries on private networks. As a consequence, `ProjectHelmChartRepository` resources that pointed to internal Helm registries, such as registries on private IPv4 networks (RFC 1918), failed validation in the web console. With this release, the SSRF protection permits requests to private network addresses and in-cluster service names, but still blocks requests to `localhost`, loopback addresses, unspecified addresses, cloud metadata addresses, and Kubernetes API service names. As a result, you can use Helm chart repositories and registries on private networks. A chart URL must use an OCI scheme, or an HTTP or HTTPS scheme with a path that ends in `.tgz` or `.tar.gz`. A repository index URL must have a path that ends in `/index.yaml`. ([OCPBUGS-128587](https://redhat.atlassian.net/browse/OCPBUGS-128587))

- Before this update, during startup the default Precision Time Protocol (PTP) Operator configuration sometimes failed to be created because the webhook was not yet ready. As a consequence, the `linuxptp-daemon` service was not scheduled. With this release, the Operator waits for the webhook to become ready before creating the default PTP Operator configuration. As a result, the default PTP Operator configuration is populated reliably. ([OCPBUGS-129459](https://issues.redhat.com/browse/OCPBUGS-129459))

- Before this update, large numbers of firing alerts could make the OpenShift Container Platform web console slow or unresponsive. With this update, the notification drawer displays up to 50 alerts per group, and dashboards display up to 50 alerts per list. As a result, responsiveness is improved while preserving full counts and links to all alerts. ([OCPBUGS-133333](https://issues.redhat.com/browse/OCPBUGS-133333))

- Before this update, during etcd encryption key rotation, re-encryption of orphaned objects in deleted namespaces was skipped. As a consequence, premature key retirement and API server failures occurred. With this release, this type of data is automatically rewritten with the current encryption key before retiring older keys. As a result, the API server remains available. ([OCPBUGS-135096](https://redhat.atlassian.net/browse/OCPBUGS-135096))

- Before this update, revealed values on the **Secret** details page could automatically become hidden when the page refreshed. With this release, the reveal state is preserved so that values remain visible until you click **Hide values**. As a result, secret values are not unexpectedly hidden. ([OCPBUGS-135259](https://issues.redhat.com/browse/OCPBUGS-135259))

- Before this update, when the `current-machine-os-build` annotation on a `MachineOSConfig` custom resource pointed to a build that no longer existed, the Machine Config Controller repeatedly logged errors and failed to update the machine config pool. As a consequence, machine config pools remained stuck at `0 machines configured` when using Image Mode. With this release, the Machine Config Controller correctly handles missing build references and creates new builds as needed. As a result, machine config pools update successfully in Image Mode. ([OCPBUGS-135360](https://issues.redhat.com/browse/OCPBUGS-135360))

- Before this update, the Cluster Autoscaler Cluster API provider could repeatedly reduce a node group target size for the same pending machine, potentially reducing the group to its minimum size. With this release, the provider skips pending machines that are already marked for deletion. The provider also skips stale pending-machine deletion requests for machines that have since registered as nodes, so that those nodes go through the normal scale-down checks. ([OCPBUGS-140547](https://issues.redhat.com/browse/OCPBUGS-140547))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:95409 - OpenShift Container Platform 4.17.42 bug fix and security update

Issued: 9 November 2026

OpenShift Container Platform release 4.17.42 is now available. The list of fixed bugs that are included in the update is documented in the [RHSA-2026:95409](https://access.redhat.com/errata/RHSA-2026:95409) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:95407](https://access.redhat.com/errata/RHBA-2026:95407) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.42 --pullspecs
```

### Fixed issues

The following issues are fixed for this release:

- Before this update, JSON merge patches could bypass field-level Common Expression Language (CEL) immutability rules on the `HostedCluster` custom resource by removing the `spec.infraID` or `spec.clusterID` specifications. As a consequence, the controller re-provisioned the infrastructure and orphaned existing resources. With this release, parent-level CEL validation rules reject API requests attempting to clear these fields. ([OCPBUGS-129443](https://issues.redhat.com/browse/OCPBUGS-129443))

- Before this update, when reconciling virtual machines (VMs) on Microsoft Azure, a creation operation could fail and leave a virtual network interface controller (NIC) attached to a load balancer without a corresponding VM. As a consequence, the load balancer could not be used until the orphaned NIC was removed. With this release, the reconciler cleans up orphaned NICs when VM creation fails. As a result, load balancers are not blocked by orphaned NICs after failed VM creation. ([OCPBUGS-133099](https://issues.redhat.com/browse/OCPBUGS-133099))

- Before this update, an infinite boot loop occurred during Lenovo SR645 V3 hardware provisioning after Red Hat Enterprise Linux CoreOS (RHCOS) was written to the disk. As a consequence, the host stalled on a boot option restoration screen and could not complete the provisioning. With this release, the `ironic` resource skips setting the boot device. As a result, non-volatile random-access memory (NVRAM) loss does not occur, and provisioning succeeds. ([OCPBUGS-134138](https://issues.redhat.com/browse/OCPBUGS-134138))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:92994 - OpenShift Container Platform 4.17.41 bug fix and security update

Issued: 3 November 2026

OpenShift Container Platform release 4.17.41 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:92994](https://access.redhat.com/errata/RHSA-2026:92994) advisory. The RPM packages that are included in the update are provided by the [RHSA-2026:92995](https://access.redhat.com/errata/RHSA-2026:92995) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.41 --pullspecs
```

### Fixed issues

There are no notable fixed issues in this release.

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:89626 - OpenShift Container Platform 4.17.40 bug fix and security update

Issued: 26 October 2026

OpenShift Container Platform release 4.17.40 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:89626](https://access.redhat.com/errata/RHSA-2026:89626) advisory. The RPM packages that are included in the update are provided by the [RHSA-2026:89229](https://access.redhat.com/errata/RHSA-2026:89229) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.40 --pullspecs
```

### Fixed issues

- Before this update, when you navigated to a **Terminal** tab of a node in the OpenShift Container Platform web console, the component checked for the debug pod even if the pod was still being created. As a consequence, a `Debug pod not found or was deleted.` error appeared before the terminal loaded successfully. With this release, a loading spinner is shown when the debug pod is being created, and the cleanup logic guards against an undefined namespace to prevent errors on early unmount. As a result, the **Terminal** tab of a node loads without displaying a false error message. ([OCPBUGS-111098](https://issues.redhat.com/browse/OCPBUGS-111098))

- Before this update, the boot image controller required an exact match between machine set failure domains and the platform’s configured failure domains. As a consequence, machine sets with valid but non-matching failure domain configurations were skipped during boot image updates. With this release, the boot image controller accepts machine sets with compatible failure domain configurations even when they do not exactly match the platform configuration. As a result, boot images are updated correctly across all valid machine sets. ([OCPBUGS-129667](https://issues.redhat.com/browse/OCPBUGS-129667))

- Before this update, the OpenShift Container Platform web console expected an Ingress Controller to exist even when the Ingress capability was disabled in hosted control plane clusters. As a consequence, hosted control plane clusters with disabled Ingress capability could not access the web console. With this release, the web console correctly handles hosted control plane clusters without Ingress Controllers. As a result, the web console is accessible in hosted control plane environments with disabled Ingress capability. ([OCPBUGS-130936](https://issues.redhat.com/browse/OCPBUGS-130936))

- Before this update, selecting a specific project in the project selector caused the **Namespace** column to be hidden on the **Pods** tab on the Node Details page, even when Namespace was enabled under **Manage Columns**. As a consequence, users could not determine which namespace each pod belonged to, even though the tab displayed pods from multiple namespaces. With this release, the **Namespace** column is displayed correctly on the **Node Details Pods** tab regardless of the selected project. As a result, users can identify the namespace of each pod when viewing the **Pods** tab on a node. ([OCPBUGS-132569](https://issues.redhat.com/browse/OCPBUGS-132569))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:83702 - OpenShift Container Platform 4.17.39 bug fix and security update

Issued: 20 October 2026

OpenShift Container Platform release 4.17.39 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:83702](https://access.redhat.com/errata/RHSA-2026:83702) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:83700](https://access.redhat.com/errata/RHBA-2026:83700) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.39 --pullspecs
```

### Fixed issues

- Before this update, the `AWSMachine` controller was requeuing machine instances before confirming the presence of tags. As a consequence, duplicate Amazon Web Services (AWS) EC2 instances were created. With this release, the `AWSMachine` controller verifies tags before requeuing instances. As a result, duplicate EC2 instances are not created. ([OCPBUGS-112498](https://issues.redhat.com/browse/OCPBUGS-112498))

- Before this update, when you removed failure domains from the infrastructure specification, the VMware vSphere Problem Detector (VPD) logged errors about failure domain labels missing from nodes. As a consequence, VPD logged warnings that were not relevant. With this release, VPD improves processing logic for failure domain changes in the infrastructure specification. As a result, these unnecessary warnings do not appear. ([OCPBUGS-127130](https://issues.redhat.com/browse/OCPBUGS-127130))

- Before this update, VMware vSphere machine reconciliation made redundant vCenter API calls and repeated operations. As a consequence, heavy API load, duplicate tasks, and slower provisioning in large clusters occurred. With this release, VM state and tag lookups are cached, queries are batched, and task references are retained. As a result, provisioning is more reliable and vCenter load is reduced. ([OCPBUGS-129659](https://issues.redhat.com/browse/OCPBUGS-129659))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:79157 - OpenShift Container Platform 4.17.37 bug fix and security update

Issued: 13 October 2026

OpenShift Container Platform release 4.17.37 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:79157](https://access.redhat.com/errata/RHSA-2026:79157) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:79152](https://access.redhat.com/errata/RHBA-2026:79152) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.37 --pullspecs
```

### Fixed issues

- Before this update, the Berkeley Packet Filter (BPF) filesystem did not allow dots (".") in filenames. As a consequence, the Ingress Node Firewall could not attach rules to virtual LAN (VLAN) subinterfaces such as `bond0.12`. Attempting to pin a link for an interface containing a dot failed with an `operation not permitted` error. With this release, the Ingress Node Firewall sanitizes pin filenames by converting dots to a placeholder string. For example, `vlan.100` becomes `vlan_dot_100` before writing to the BPF filesystem. As a result, firewall rules can be successfully applied to subinterfaces such as VLANs on top of bonded interfaces. ([OCPBUGS-31495](https://issues.redhat.com/browse/OCPBUGS-31495))

- Before this update, when deploying a hosted cluster on AWS in non-commercial ISO or classified regions, the Cluster Network Operator (CNO) assumed a maximum transmission unit (MTU) of 9001 for hosted cluster nodes. Because some of these regions do not support jumbo frames at this MTU value, and the setting could not be overridden during cluster creation, networking for hosted clusters in these regions could fail to configure correctly. With this release, you can specify an OVN-Kubernetes tunnel interface MTU between 576 and 9216 at cluster creation time. You can configure this setting by using the optional, immutable `mtu` field in the `ovnKubernetesConfig` configuration of the `HostedCluster` custom resource (CR) or by using the `--ovn-kubernetes-mtu` hosted control planes CLI flag. As a result, you can successfully deploy hosted clusters in AWS regions that do not support jumbo frames, and the CNO applies the correct MTU value. ([OCPBUGS-81489](https://issues.redhat.com/browse/OCPBUGS-81489))

- Before this update, in dual-stack hosted clusters, mismatched IP SAN byte lengths such as 4-byte versus 16-byte IPv4-mapped addresses caused false validation failures. As a consequence, the Control Plane Operator was forced to continuously regenerate `kas-server-crt`, causing generation churn that could stall installations. With this release, IP SANs are normalized using `net.IP.To16()` before comparison. As a result, unnecessary certificate regeneration and continuous `kube-apiserver` rolling updates do not occur. ([OCPBUGS-112732](https://issues.redhat.com/browse/OCPBUGS-112732))

- Before this update, the `kube-apiserver-check-endpoints` container generated a TLS certificate for the `check-endpoint` service on port `17697` with a validity of only 1 second. As a consequence, the certificate expired almost immediately after generation, which differed from previous OpenShift Container Platform versions where the certificate was valid for 1 month. With this release, the `kube-apiserver-check-endpoints` container generates certificates with an appropriate validity period. As a result, the `check-endpoint` service certificate remains valid for the expected duration, consistent with previous releases. ([OCPBUGS-127407](https://issues.redhat.com/browse/OCPBUGS-127407))

- Before this update, when a node with an EgressIP was rebooted, the ovnkube-cluster-manager reassigned the EgressIP to a new node but did not immediately remove it from the rebooting node. Both the old and new nodes responded to ARP requests for the same IP address. As a consequence, this MAC address flapping could cause network switches, firewalls, or other devices to malfunction or block EgressIP traffic. With this release, nftables rules block ARP responses from the old node after EgressIP migration. As a result, EgressIP failover completes without MAC address conflicts during node reboots. ([OCPBUGS-128910](https://issues.redhat.com/browse/OCPBUGS-128910))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:74383 - OpenShift Container Platform 4.17.36 bug fix and security update

Issued: 06 October 2026

OpenShift Container Platform release 4.17.36 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:74383](https://access.redhat.com/errata/RHSA-2026:74383) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:74378](https://access.redhat.com/errata/RHBA-2026:74378) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.36 --pullspecs
```

### Fixed issues

- Before this update, the `kube-apiserver-to-kubelet` client signer certificate was being refreshed every 30 days despite having a 365-day validity period. With this release, the refresh interval is corrected to 292 days, 80% of validity, which is consistent with other signers. As a result, certificate rotations are prevented and the signer behavior is aligned with the intended configuration. ([OCPBUGS-88326](https://issues.redhat.com/browse/OCPBUGS-88326))

- Before this update, the `IngressNodeFirewall` custom resource (CR) could not apply rules on sub-interfaces with dotted names because the Berkeley Packet Filter (BPF) file system did not allow dots (".") in the filenames. With this release, the dots in the interface names are replaced by a placeholder before writing to the BPF file system. As a result, the `IngressNodeFirewall` CR can apply rules on the sub-interfaces. ([OCPBUGS-97799](https://issues.redhat.com/browse/OCPBUGS-97799))

- Before this update, the machine controller in the Hosted Cluster Config Operator (HCCO) included non-routable OVN-Kubernetes routes in the node network configuration. As a consequence, it caused networking conflicts and routing issues. With this release, non-routable routes are filtered out during configuration. As a result, networking conflicts are resolved. ([OCPBUGS-98327](https://issues.redhat.com/browse/OCPBUGS-98327))

- Before this update, when you removed a `MachineConfig` resource that required a revert to a `MachineOSBuild` in a terminal state, the digested image push configuration was not changed. As a consequence, the associated `MachineConfigPool` resource was stuck in an `Updating` state. With this release, terminal builds update correctly when the digested image push configuration changes, enabling image reuse for a new build. As a result, you can successfully delete `MachineConfig` resources in an image mode cluster. ([OCPBUGS-127254](https://issues.redhat.com/browse/OCPBUGS-127254))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:71453 - OpenShift Container Platform 4.21.35 bug fix and security update

Issued: 29 September 2026

OpenShift Container Platform release 4.17.35 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:71453](https://access.redhat.com/errata/RHSA-2026:71453) advisory. The RPM packages that are included in the update are provided by the [RHSA-2026:71443](https://access.redhat.com/errata/RHSA-2026:71443) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.35 --pullspecs
```

### Fixed issues

- Before this update, the Berkeley Packet Filter (BPF) filesystem did not allow dots (".") in filenames. As a consequence, the Ingress Node Firewall could not attach rules to virtual LAN (VLAN) subinterfaces such as `bond0.12`. Attempting to pin a link for an interface containing a dot failed with an `operation not permitted` error. With this release, the Ingress Node Firewall sanitizes pin filenames by converting dots to a placeholder string. For example, `vlan.100` becomes `vlan_dot_100` before writing to the BPF filesystem. As a result, firewall rules can be successfully applied to subinterfaces such as VLANs on top of bonded interfaces. ([OCPBUGS-97799](https://redhat.atlassian.net/browse/OCPBUGS-97799))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:68546 - OpenShift Container Platform 4.17.34 bug fix and security update

Issued: 22 September 2026

OpenShift Container Platform release 4.17.34 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:68546](https://access.redhat.com/errata/RHSA-2026:68546) advisory. The RPM packages that are included in the update are provided by the [RHSA-2026:68538](https://access.redhat.com/errata/RHSA-2026:68538) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.34 --pullspecs
```

### Fixed issues

- Before this update, the GatewayClass controller set up watches on the Operator Lifecycle Manager (OLM) `Subscription` and `InstallPlan` resources without checking whether the capability was enabled. As a consequence, startup blocks on clusters without OLM occurred. With this release, the `Subscription` and `InstallPlan` watches and the status controller `subscriptionCache` creation are guarded with an `OperatorLifecycleManagerEnabled` check. As a result, the GatewayClass controller starts successfully and the Gateway API functions correctly on non-OLM clusters. ([OCPBUGS-93736](https://issues.redhat.com/browse/OCPBUGS-93736))

- Before this update, the Google Cloud cloud controller manager could not properly adhere to the `node.kubernetes.io/exclude-from-external-load-balancers` label when selecting load balancer backend nodes on Google Cloud clusters. As a consequence, primary nodes with the exclusion label were still added as backends to external load balancers. With this release, the cloud controller manager correctly checks for the exclusion label. As a result, primary nodes with the `node.kubernetes.io/exclude-from-external-load-balancers` label are not included as load balancer backends. ([OCPBUGS-115261](https://issues.redhat.com/browse/OCPBUGS-115261))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:66352 - OpenShift Container Platform 4.17.33 bug fix and security update

Issued: 15 September 2026

OpenShift Container Platform release 4.17.33 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:66352](https://access.redhat.com/errata/RHSA-2026:66352) advisory. The RPM packages that are included in the update are provided by the [RHSA-2026:66350](https://access.redhat.com/errata/RHSA-2026:66350) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.33 --pullspecs
```

### Fixed issues

- Before this update, the collection and emission of SELinux conflict metrics was inefficient and consumed excessive system resources. As a consequence, cluster performance degraded during metric collection cycles, leading to delayed reporting and high CPU overhead. With this release, the collection and emission logic is optimized to streamline data processing. As a result, metric collection is now significantly faster, improving overall cluster performance and responsiveness. ([OCPBUGS-87157](https://issues.redhat.com/browse/OCPBUGS-87157))

- Before this update, the `GetMarketplaceImage` function for the installation program experienced timeout issues because the function used a deprecated SDK that lacked a retry mechanism. As a consequence, the marketplace image fetch failed, which terminated the installation. With this release, the timeout for retrieving marketplace images is increased from 30 seconds to five minutes because the `GetMarketplaceImage` function now uses the new Azure SDK to retry requests. As a result, timeout issues do not cause installation failure. ([OCPBUGS-112472](https://issues.redhat.com/browse/OCPBUGS-112472))

- Before this update, the short description for the `info` command in the Performance Profile Creator (PPC) tool was not updated after the cluster inspection was moved. As a consequence, inconsistencies between the parent help and the info help occurred when you ran the PPC tool. With this release, the short description for the `info` command in the PPC tool is updated to match the current CLI. As a result, the help inconsistencies do not occur when you run the tool. ([OCPBUGS-114931](https://issues.redhat.com/browse/OCPBUGS-114931))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:63046 - OpenShift Container Platform 4.17.32 bug fix and security update

Issued: 08 September 2026

OpenShift Container Platform release 4.17.32 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:63046](https://access.redhat.com/errata/RHSA-2026:63046) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:63040](https://access.redhat.com/errata/RHBA-2026:63040) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.32 --pullspecs
```

### Fixed issues

- Before this update, in vSphere installer-provisioned infrastructure clusters using static IPs, the control plane machine set (CPMS) Operator was not copying the name server into the CPMS when the CPMS was deleted. As a consequence, the CPMS Operator would identify current control plane machines as not valid and would identify the control plane machines as needing to be recreated. With this release, the CPMS Operator logic is updated to copy the name server definition into the CPMS when the clusters used static IPs. As a result, the name server information is configured in the CPMS when recreating the CPMS cluster instance. ([OCPBUGS-90510](https://issues.redhat.com/browse/OCPBUGS-90510))

- Before this update, the web console required cloud credentials during Operator installation on Workload Identity clusters. With this release, cloud provider fields are optional during Operator installation. ([OCPBUG-113732](https://redhat.atlassian.net/browse/OCPBUGS-113732))

- Before this update, the Node Tuning Operator reconciliation used the rate-limited work queue for all event enqueues. As a consequence, node-tuning configuration was delayed for cluster notes greater than 100. With this release, the Node Tuning Operator reconciliation loop uses the rate-limited work queue only for failures instead of all event enqueues. As a result, node-tuning configuration for cluster nodes greater than 100 is not delayed. ([OCPBUG-114013](https://redhat.atlassian.net/browse/OCPBUGS-114013))

- Before this update, the Machine Config Controller (MCC) `EventRecorder` was initialized with the client set scheme specific to the MachineConfigOperator (MCO), which did not include core Kubernetes types such as `Node`. As a consequence, drain failure events were silently dropped when a node drain failed, for example, due to a blocking `PodDisruptionBudget` parameter. When a node drain failed, the expected warning events, such as the `DrainThresholdExceeded` event, were not emitted. This issue made drain failures more difficult to diagnose and observe. With this release, the `EventRecorder` scheme is updated to include the core Kubernetes types, which ensures that drain failure events are correctly recorded against `Node` objects. As a result, drain failure events are correctly emitted, which improves observability for node drain issues. ([OCPBUG-114391](https://redhat.atlassian.net/browse/OCPBUGS-114391))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:60477 - OpenShift Container Platform 4.17.31 bug fix and security update

Issued: 01 September 2026

OpenShift Container Platform release 4.17.31 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:60477](https://access.redhat.com/errata/RHSA-2026:60477) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:60450](https://access.redhat.com/errata/RHBA-2026:60450) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.31 --pullspecs
```

### Fixed issues

- Before this update, Image-Based Installation (IBI) with a proxy configuration wrote the user-provided `noProxy` value directly into the cluster configuration without adding the cluster, service, and machine network Classless Inter-Domain Routing (CIDR) blocks and internal host names required for in-cluster communication. As a consequence, the `noProxy` value did not match the proxy settings applied by the Machine Config Operator template, causing the Operator to detect a configuration drift and trigger an additional node reboot during installation. With this release, IBI enriches the `noProxy` setting by using the same logic as standard installations, aligning the initial proxy configuration with the Machine Config Operator template and preventing the extra reboot. ([OCPBUGS-60993](https://issues.redhat.com/browse/OCPBUGS-60993))

- Before this update, the Go OpenSSL FIPS provider could potentially overwhelm the `libcrypto` library with concurrent requests. As a consequence, processes could hit the `maxThreads` limit of 10,000 and crash. With this release, the Go OpenSSL FIPS provider is updated to limit concurrent requests to the `libcrypto` library to four times the number of CPUs, buffering requests as lightweight Go routines. As a result, processes avoid the `maxThreads` limit and do not crash. ([OCPBUGS-112086](https://issues.redhat.com/browse/OCPBUGS-112086))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:57801 - OpenShift Container Platform 4.17.30 bug fix and security update

Issued: 25 August 2026

OpenShift Container Platform release 4.17.30 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:57801](https://access.redhat.com/errata/RHSA-2026:57801) advisory. The RPM packages that are included in the update are provided by the [RHSA-2026:57456](https://access.redhat.com/errata/RHSA-2026:57456) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.30 --pullspecs
```

### Enhancements

- Clusters that report telemetry will now report the number and the kind of `UserDefinedNetwork` and `ClusterUserDefinedNetwork` resources in use. ([OCPBUGS-54806](https://redhat.atlassian.net/browse/OCPBUGS-54806))

### Fixed issues

- Before this update, when you viewed Quick Start `{{execute}}` code snippets in the OpenShift Container Platform web console, leading whitespace in the code block could render as an empty line before the command text. As a consequence, execute snippets across Quick Starts could display an extra blank line above the command, making the content harder to read. With this release, leading whitespace rendering in Quick Start execute code snippets is corrected. As a result, execute code blocks display the command text without a spurious empty line above it. ([OCPBUGS-105864](https://redhat.atlassian.net/browse/OCPBUGS-105864))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:54602 - OpenShift Container Platform 4.17.29 bug fix and security update

Issued: 18 August 2026

OpenShift Container Platform release 4.17.29 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:54602](https://access.redhat.com/errata/RHSA-2026:54602) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:54598](https://access.redhat.com/errata/RHBA-2026:54598) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.29 --pullspecs
```

### Fixed issues

- Before this update, when you opened the **Quick Starts** page in the OpenShift Container Platform web console with the language set to Chinese (zh-CN), Quick Starts chrome strings loaded the console-app resource bundle using the full locale code (`zh-CN`) instead of the language-only bundle (`zh`) used by the rest of the console. As a consequence, filter labels, status text, and item counts on the **Quick Starts** page could remain in English even though other console UI was translated. With this release, Quick Starts load the console-app bundle using `i18next` resolved language (falling back to `en`) and guard against missing bundles. As a result, Quick Starts chrome text displays correctly in Chinese and other locale variants. ([OCPBUGS-100058](https://redhat.atlassian.net/browse/OCPBUGS-100058))

- Before this update, on a Telecom Boundary Clock (T-BC) PTP configuration, `ts2phc` could start before the upstream PTP source was stable enough and before `phc2sys` was ready. As a consequence, the T-BC took a long time to converge, and `phc2sys` could adjust the system clock too early based on an irrelevant `ts2phc` offset. With this release, `ts2phc` start on T-BC is delayed until the upstream source is qualified and `phc2sys` is ready; T-GM behavior is unchanged. As a result, T-BC no longer starts `ts2phc` against an unqualified upstream source. ([OCPBUGS-105275](https://redhat.atlassian.net/browse/OCPBUGS-105275))

- Before this update, when you added a new vSphere failure domain that used a MachineSet with a custom `providerSpec.Template` name, the Machine Config Operator boot image controller looked up the VM template only by its own computed name and ignored `providerSpec.Template` name. As a consequence, reconciliation for that failure domain could fail, and a customer-managed VM with the same computed name outside the MCO workspace folder could be mistaken for the MCO template and overwritten. With this release, the controller checks `providerSpec.Template` first, falls back to the computed name only when the template is not found, creates the template from the OVA when needed, and leaves name matches outside `providerSpec.Workspace.Folder` untouched. As a result, new vSphere failure domains with custom template names reconcile successfully, and customer-managed VMs outside the MCO workspace folder are no longer at risk of being overwritten. ([OCPBUGS-105303](https://redhat.atlassian.net/browse/OCPBUGS-105303))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:51025 - OpenShift Container Platform 4.17.28 bug fix and security update

Issued: 11 August 2026

OpenShift Container Platform release 4.17.28 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:51025](https://access.redhat.com/errata/RHSA-2026:51025) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:51020](https://access.redhat.com/errata/RHBA-2026:51020) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.28 --pullspecs
```

### Fixed issues

- Before this update, gateway pods used by layered products such as Red Hat OpenShift AI and Red Hat Connectivity Link did not respect the cluster-wide egress proxy configuration when attempting to pull `Wasm` plugins. As a consequence, in disconnected environments behind an enterprise HTTP proxy, the Gateway pods could not download the required `Wasm` plugins. This situation resulted in HTTP 403 role-based access control (RBAC) errors and failed inference requests. With this release, the Ingress Operator configures the Istio control plane to respect the cluster-wide egress proxy configuration (`proxies.config.openshift.io/cluster`). As a result, Gateway pods successfully pull `Wasm` plugins in proxied environments without requiring manual configuration. ([OCPBUGS-99453](https://redhat.atlassian.net/browse/OCPBUGS-99453))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:48670 - OpenShift Container Platform 4.17.27 bug fix and security update

Issued: 04 August 2026

OpenShift Container Platform release 4.17.27 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:48670](https://access.redhat.com/errata/RHSA-2026:48670) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:48668](https://access.redhat.com/errata/RHBA-2026:48668) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.27 --pullspecs
```

### Enhancements

OpenShift Container Platform 4.21 support for installing a cluster without an external registry (Technology Preview)
As a Technology Preview feature, you can deploy a 4.21 cluster without an external registry, using self-contained installation media that also provides a simplified user interface similar to the Assisted Installer during on-premise installations.

For more information, see [Installing a cluster without an external registry](../installing/installing_with_agent_based_installer/installing-ove.xml#installing-ove).

### Fixed issues

- Before this update, the installation program did not support the Azure Government API version `2019-11-01` for `storageAccounts`, which caused the installation program to fail. As a consequence, users were unable to create clusters in Azure Government environments. With this release, the Azure client has been updated to support the correct API version for `storageAccounts`. As a result, Azure Government users can now successfully create clusters while using boot diagnostics with a custom storage account. ([OCPBUGS-76552](https://redhat.atlassian.net/browse/OCPBUGS-76552))

- Before this update, the upgrade to the multicluster engine (MCE) for Kubernetes Operator 2.11.0 caused incorrect cluster network classless inter-domain routing (CIDR) validation. This issue falsely flagged Open Virtual Networking (OVN) internal interfaces as conflicting with CIDR. As a consequence, deployment issues with OVN-Kubernetes networking occurred in MCE 2.11.0. With this release, the CIDR validation logic in MCE 2.11.0 excludes OVN-Kubernetes internal overlay IP addresses from conflict detection. As a result, KubeVirt node pools do not report false cluster network conflict issues after upgrading to MCE 2.11.0. ([OCPBUGS-97922](https://redhat.atlassian.net/browse/OCPBUGS-97922))

- Before this update, when telemeter-client availability flickered because of monitoring pod restarts or node disruptions, the Console Operator produced different `ConfigMap` content on each sync cycle. As a consequence, continuous console pod rollouts deleted in-memory sessions and logged users out of the OpenShift Container Platform web console approximately every five minutes. With this release, the telemetry configuration always produces a stable key set regardless of telemeter-client availability. As a result, unnecessary console pod rollouts are prevented and you are not logged out unexpectedly. ([OCPBUGS-98987](https://redhat.atlassian.net/browse/OCPBUGS-98987))

- Before this update, during pod deletion on localnet topologies with interconnect, the `enableSourceLSPFailedLiveMigration` attribute attempted to re-enable the logical switch port (LSP) of the source pod after a failed live migration. This occurred even if the source pod was not on the local node. As a consequence, target pod cleanup was blocked, creating a stale LSP for an already deleted virtual machine and causing a loss of network connectivity. With this release, a locality guard ensures that the source LSP is re-enabled only when the source pod is scheduled in the local zone or the network uses layer2 interconnect transport. As a result, the system prevents stale LSPs and maintains network connectivity after a live migration. ([OCPBUGS-99276](https://redhat.atlassian.net/browse/OCPBUGS-99276) and [OCPBUGS-99277](https://redhat.atlassian.net/browse/OCPBUGS-99277))

- Before this update, cron job objects with specified `.spec.timeZone` fields caused the kube-state-metrics (KSM) pod to fail and stop reporting all cluster metrics. With this release, the KSM pod skips cron jobs with unparseable schedules instead of failing. A new `kube_cronjob_schedule_invalid` metric identifies these specific issues. As a result, the KSM pod remains stable and continues serving metrics for all cluster resources, even when individual cron jobs have schedules or time zones that cannot be parsed. ([OCPBUGS-99400](https://redhat.atlassian.net/browse/OCPBUGS-99400))

- Before this update, Alertmanager crashed because the `tzdata` package was missing in the OpenShift Container Platform base images. This issue caused the absence of the `/usr/share/zoneinfo` directory. As a consequence, Alertmanager pods failed to start, which made time-based alerts inaccessible for the time zones. With this release, the `tzdata` package has been reinstated in OpenShift Container Platform images. As a result, Alertmanager does not crash on startup when location fields are present in the `active_interval` or `mute_interval` entries. ([OCPBUGS-99446](https://redhat.atlassian.net/browse/OCPBUGS-99446))

- Before this update, the web console storage unit parser treated a `findIndex` result of `0` for the largest unit, `Ei` or `EiB`, as not found, and the binary byte unit list omitted `EiB`. As a consequence, creating a persistent volume claim (PVC) with an exbibyte-sized request, for example `1Ei` or `1EiB`, displayed the requested capacity as `0 B` on the PVC details page, even though the API stored the correct value. With this release, the unit lookup logic recognizes index `0` as valid and includes `EiB` in the binary byte units used for humanization. As a result, the PVC details page displays the correct capacity, for example `1 EiB`, when storage is requested in exbibyte units. ([OCPBUGS-99544](https://redhat.atlassian.net/browse/OCPBUGS-99544))

- Before this update, locale files under `locales/{xx}/olm.json` translated the Kubernetes custom resource kind names `CatalogSource` and `OperatorGroup` into local languages. As a consequence, in non-English UI locales, Operator Lifecycle Manager (OLM) pages displayed localized labels for these resource kinds that did not match the API, the CLI (`oc`), or YAML, which caused inconsistency and confusion. With this release, the canonical English kind names `CatalogSource` and `OperatorGroup` are restored in the affected OLM locale files so that they are not translated. As a result, `CatalogSource` and `OperatorGroup` labels are in English across all locales and stay consistent with the API and CLI. ([OCPBUGS-99546](https://redhat.atlassian.net/browse/OCPBUGS-99548))

- Before this update, on hosted control plane (HCP) clusters where the management cluster required a proxy for outbound internet access, the `Konnectivity` proxy sidecar containers did not receive the management cluster proxy environment variables such as `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY`. As a consequence, cloud API calls to {aws}, {azure}, or {ibm-cloud} endpoints made through the direct cloud API bypass path failed with TLS handshake timeouts. With this release, management cluster proxy environment variables are propagated to the `Konnectivity` sidecar containers when the direct cloud API connection feature is enabled. As a result, cloud API calls succeed through the proxy. ([OCPBUGS-99646](https://redhat.atlassian.net/browse/OCPBUGS-99646))

- Before this update, the Cluster Monitoring Operator (CMO) checked only the `openshift-config/pull-secret` for the `cloud.openshift.com` authentication token used by the telemeter client. As a consequence, on platforms where this secret did not contain the token, such as the Microsoft Azure Red Hat OpenShift hosted control plane, the telemeter client was not deployed, which prevented cluster registration in Red Hat OpenShift Cluster Manager. With this release, the CMO falls back to `kube-system/global-pull-secret` if the token is not found in the primary secret. As a result, the telemeter client is deployed correctly. ([OCPBUGS-99763](https://redhat.atlassian.net/browse/OCPBUGS-99763))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:44267 - OpenShift Container Platform 4.17.26 bug fix and security update

Issued: 28 July 2026

OpenShift Container Platform release 4.17.26 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:44267](https://access.redhat.com/errata/RHSA-2026:44267) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:44260](https://access.redhat.com/errata/RHBA-2026:44260) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.26 --pullspecs
```

### Fixed issues

- Before this update, the Operator used the `reflect.DeepEqual` parameter for node label comparison which required an exact label match instead of Kubernetes label selector semantics. As a consequence, the `IngressNodeFirewallNodeState` objects were not created for nodes added after the Operator startup. With this release, the `reflect.DeepEqual` parameter is replaced with the `labels.SelectorFromSet().Matches()` parameter for correct Kubernetes label selector matching. As a result, the Operator correctly creates the `IngressNodeFirewallNodeState` object for dynamically added nodes and label changes. ([OCPBUGS-94092](https://redhat.atlassian.net/browse/OCPBUGS-94092))

- Before this update, the Cluster Ingress Operator (CIO) log level was changed from `DEBUG` to `INFO`, but the `recorder.Event()` function calls continued to be echoed by controller-runtime only at the `DEBUG` level. As a consequence, operational events such as certificate lifecycle, DNS record changes, and IngressController status updates were no longer visible in the Operator logs. With this release, explicit `log.Info()` function calls are added alongside each `recorder.Event()` function call. As a result, the same information is emitted at `INFO` level and the operational events are visible in the Operator logs at `INFO` level.([OCPBUGS-94189](https://redhat.atlassian.net/browse/OCPBUGS-94189))

- Before this update, when OVN-Kubernetes updated NetworkPolicy address sets for User Defined Networks, address set updates could fail with an `object not found` error if the address set was missing from the local cache. As a consequence, pods on affected User Defined Networks could fail service connectivity and health checks, and a restart of `ovnkube-controller` was required to recover. With this release, address set updates no longer treat a missing cache entry as a hard failure and allow the address set to be created when needed. As a result, NetworkPolicy address sets for User Defined Networks update correctly without requiring an `ovnkube-controller` restart. ([OCPBUGS-98398](https://redhat.atlassian.net/browse/OCPBUGS-98398))

- Before this update, the Cluster Ingress Operator on OpenShift Container Platform 4.21 pinned Istio to v1.27.3, which was missing security fixes available in newer patch releases. As a consequence, Gateway API deployments ran an Istio control plane with known CVE vulnerabilities that had already been fixed upstream. With this release, the default Istio version is updated from v1.27.3 to v1.27.8, which includes the latest security fixes for the 1.27 stream. As a result, Gateway API deployments on OpenShift Container Platform 4.21 run Istio v1.27.8 with important CVE fixes applied. ([OCPBUGS-98966](https://redhat.atlassian.net/browse/OCPBUGS-98966))

- Before this update, when you navigated to the **Cluster Dashboard Overview** page and clicked the **Insights** window on the **Status** card, an underlying UI component rendered the text incorrectly. As a consequence, the icons for the four severity levels (**Critical**, **Important**, **Moderate**, and **Low**) appeared, but the actual issue counts and the links to the **Insights** advisor were missing. With this release, the link component inside the **Insights** severity window is updated to ensure that the text and links render properly. As a result, each severity level in the **Insights** window now successfully displays its icon, the correct issue count, and a clickable link to the **Insights** advisor. ([OCPBUGS-99163](https://redhat.atlassian.net/browse/OCPBUGS-99163))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:40792 - OpenShift Container Platform 4.17.25 bug fix and security update

Issued: 21 July 2026

OpenShift Container Platform release 4.17.25 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:40792](https://access.redhat.com/errata/RHSA-2026:40792) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:40778](https://access.redhat.com/errata/RHBA-2026:40778) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.25 --pullspecs
```

### Fixed issues

- Before this update, the `nested-container` Security Context Constraint (SCC) used an incorrect specification for UID ranges, causing the UID ranges to be completely missing. As a consequence, pods using the `nested-container` SCC did not have the expected UID range constraints applied. With this release, the SCC correctly uses `uidRangeMin` and `uidRangeMax` fields to specify the UID range from `0` to `65534` so that the `nested-container` SCC properly enforces UID range constraints. ([OCPBUGS-81747](https://redhat.atlassian.net/browse/OCPBUGS-81747))

- Before this update, the Cluster API image overrides logic did not detect registry configuration. As a consequence, images were always pulled from `quay.io`, and registry overrides had no effect. The rest of the payload properly applied the overrides. With this release, the Cluster API image override logic detects the registry configuration and follows it. As a result, images are downloaded from the correct registry. For this feature to work as intended in environments where registry overrides are applied, 4.20.10 images must be mirrored to the target registry. Otherwise, images are not pulled and clusters are not created. ([OCPBUGS-86295](https://redhat.atlassian.net/browse/OCPBUGS-86295))

- Before this update, in Telecom Boundary Clock (T-BC) configurations, the `cloud-event-proxy` parameter previously derived the `CLOCK_REALTIME` (E3) sync state incorrectly due to conflicting code paths and race conditions. As a consequence, status inconsistencies and inaccurate reporting occurred. With this release, the `phc2sys` service is the sole publisher of E3, which uses the `worst_of(phc2sys_state, E1_state)` logic and removes the unstable `masterOffsetSource` check. As a result, the `CLOCK_REALTIME` state now accurately reflects the `phc2sys` service offset and upstream PTP lock status. ([OCPBUGS-88704](https://redhat.atlassian.net/browse/OCPBUGS-88704))

- Before this update, when you provisioned machines on an OpenStack cloud provider that does not support the optional Standard Attributes Tag extension, the Machine API Provider for OpenStack (MAPO) attempted to apply port tags during network port creation. As a consequence, network port creation failed and machine provisioning did not complete. With this release, MAPO checks whether the OpenStack Neutron `standard-attr-tag` extension is available before applying port tags. If the extension is not supported, MAPO skips tag assignment during provisioning. If you explicitly configure port tags on an unsupported OpenStack deployment, MAPO returns an error that prompts you to remove the port tags configuration. As a result, machine provisioning completes successfully on OpenStack deployments that do not support the tag extension. ([OCPBUGS-97825](https://redhat.atlassian.net/browse/OCPBUGS-97825))

- Before this update, when multiple node pools in a hosted cluster on AWS referenced subnets in the same availability zone (AZ), VPC endpoint reconciliation failed with an AWS `DuplicateSubnetsInSameZone` error. The AWS API requires at most one subnet per AZ per VPC endpoint, so affected clusters experienced indefinite endpoint unavailability. With this update, the Control Plane Operator deduplicates subnets by AZ before calling the AWS endpoint API, selecting one subnet per AZ deterministically. VPC endpoint reconciliation no longer fails due to multiple subnets in the same AZ. ([OCPBUGS-93927](https://redhat.atlassian.net/browse/OCPBUGS-93927))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:37186 - OpenShift Container Platform 4.17.24 bug fix and security update

Issued: 14 July 2026

OpenShift Container Platform release 4.17.24 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:37186](https://access.redhat.com/errata/RHSA-2026:37186) advisory. There are no RPM packages for this release.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.24 --pullspecs
```

### Fixed issues

- Before this update, when you filtered projects on the **Projects** list page in the OpenShift Container Platform web console, the filter matched only the project `metadata.name` value and not the display name stored in the `openshift.io/display-name` annotation. As a consequence, typing a project’s display name in the filter toolbar returned no results even when a matching project existed. With this release, the **Projects** list filter includes the display name in its matching logic for both fuzzy and exact search modes. As a result, you can filter projects by either their technical name or their display name. ([OCPBUGS-90498](https://redhat.atlassian.net/browse/OCPBUGS-90498))

- Before this update, when Prometheus compacted time series data, it attempted to enable direct I/O on files that were already open. Some file systems, such as IBM Storage Scale, do not support this operation. As a consequence, compaction failed with a `cannot enable Direct IO: invalid argument` error, Prometheus could not write chunks to disk, and memory usage in Prometheus pods increased until the pods hit their memory limits and restarted or affected other workloads on the node. With this release, Prometheus detects when a file system does not support direct I/O on open files and handles the condition gracefully. As a result, Prometheus writes chunks to disk and completes compaction successfully on these storage back ends. ([OCPBUGS-93920](https://redhat.atlassian.net/browse/OCPBUGS-93920))

- Before this update, the ironic-agent container image was missing the `iproute` package at runtime, which provides the `ip` command required for network configuration. As a consequence, the Ironic Python Agent (IPA) failed to heartbeat to Ironic during bare-metal node cleaning, and node cleaning operations timed out. With this release, the ironic-agent container image build process is updated to retain required packages such as `iproute` and `psmisc`. As a result, IPA completes network configuration successfully and bare-metal node cleaning operations complete without timing out. ([OCPBUGS-95062](https://redhat.atlassian.net/browse/OCPBUGS-95062))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:34764 - OpenShift Container Platform 4.17.23 fixed issues advisory

Issued: 07 July 2026

OpenShift Container Platform release 4.17.23 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:34764](https://access.redhat.com/errata/RHSA-2026:34764) advisory. There are no RPM packages for this release.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.23 --pullspecs
```

### Fixed issues

- Before this update, the Cluster Ingress Operator (CIO) hard-coded the Operator Lifecycle Manager (OLM) `redhat-operators` catalog source name when managing the OpenShift Container Platform Service Mesh (OSSM) subscription for Gateway API. In disconnected environments, the catalog source had a different name, and the CIO unconditionally overwrote it. As a consequence, Gateway API installation failed in disconnected and air-gapped environments because the OSSM subscription pointed to a catalog source that did not exist. With this release, the dependency on OLM catalog sources is removed entirely because the OLM-based OSSM installation is replaced with the Sail Library, which installs Istio directly through embedded Helm charts. As a result, Gateway API works in disconnected environments without workarounds, provided that the required container images are mirrored to an accessible registry. ([OCPBUGS-78330](https://issues.redhat.com/browse/OCPBUGS-78330))

- Before this update, enabling Gateway API on a cluster with an existing OpenShift Container Platform Service Mesh (OSSM) installation caused the Cluster Ingress Operator to take over or duplicate the OSSM subscription, which resulted in unexpected behavior. With this release, the OLM-based OSSM installation is replaced with the Sail Library, which installs Istio directly without OLM subscriptions. As a result, existing OSSM installations are not affected when Gateway API is enabled.([OCPBUGS-82146](https://issues.redhat.com/browse/OCPBUGS-82146))

- Before this update, the Cluster Ingress Operator (CIO) depended on the Marketplace capability to install OpenShift Container Platform Service Mesh (OSSM) through Operator Lifecycle Manager (OLM) for Gateway API. On clusters where the Marketplace capability was disabled, such as disconnected clusters that cannot reach external catalog sources, the CIO could not create or manage the OLM subscription and the Istio control plane never started. As a consequence, Gateway API did not function on these clusters. When the GatewayClass was created, the `istiod-openshift-gateway` pod did not start. With this release, the OLM-based OSSM installation is replaced with the Sail Library, which installs Istio directly through embedded Helm charts. As a result, the dependency on the Marketplace capability is removed and Gateway API works on disconnected clusters and other environments without the Marketplace capability, provided that the required container images are mirrored to an accessible registry. ([OCPBUGS-85550](https://issues.redhat.com/browse/OCPBUGS-85550))

- Before this update, deleting a BareMetalHost (BMH) that referenced a pre-provisioning network data Secret (through the `spec.preprovisioningNetworkDataName` parameter) could report a `RegistrationError` if the Secret was removed before the BMH finished deleting. As a consequence, the BMH deletion would take minutes to complete before an eventual force-delete by the controller. With this release, the Bare Metal Operator (BMO) manages the lifecycle of that Secret in the same way as the BMC credential Secrets. The BMO now protects the Secret using a finalizer while the host is active, which prevents the Secret deletion until the finalizer is removed by the controller. As a result, the BMH is removed successfully before the Secret is allowed to be deleted. ([OCPBUGS-87964](https://issues.redhat.com/browse/OCPBUGS-87964))

- Before this update, the Cluster Ingress Operator (CIO) installed the OpenShift Container Platform Service Mesh (OSSM) Operator through OLM to provide Gateway API support. and pinned OSSM to a specific version using the `startingCSV` parameter and manual install plan approval. As a consequence, after the OSSM was already installed, the OLM ignored the `startingCSV` parameter and resolved upgrades to the channel head, which generated install plans that the CIO never approved because the version did not match. The OSSM z-stream upgrades were then blocked, which prevented CVE fixes from being delivered to clusters using the Gateway API. With this release, the OLM-based OSSM installation is replaced with the Sail Library, which installs Istio directly through embedded Helm charts. The dependency on OLM for the Gateway API is removed and clusters that are upgraded from the OLM-based path are automatically migrated to the Sail Library during the z-stream upgrade. As a result, OSSM and Istio version management is not blocked by OLM and the CVE fixes can be shipped. ([OCPBUGS-88295](https://issues.redhat.com/browse/OCPBUGS-88295))

- Before this update, when you clicked a status count, such as counts from error pods or not-ready nodes, from the **Overview** dashboard view, the resource list page opened without applying the expected filter. As a consequence, all resources were displayed instead of only the resources that matched the selected status. With this update, clicking a status count opens a filtered list page that shows only the matching resources. ([OCPBUGS-90553](https://issues.redhat.com/browse/OCPBUGS-90553))

- Before this update, during parallel single node OpenShift Container Platform deployments, specifically with hypervisor-based single node deployments, some systems would hang in the middle of the deployment due to a race condition involving the BareMetalHost (BMH) custom resource. The single node deployment was never powered on by metal3 after virtual media was attached. As a consequence, parallel deployments at scale (10+ nodes) had approximately 80% success rate, with the remaining nodes requiring manual intervention to patch the `online` field to `true` for the impacted BMH custom resources. With this release, the race condition in the BMH power-on process has been resolved. As a result, parallel single node deployments successfully power on all nodes without manual intervention, even at scale. ([OCPBUGS-90554](https://issues.redhat.com/browse/OCPBUGS-90554))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:29834 - OpenShift Container Platform 4.17.22 fixed issues advisory

Issued: 30 June 2026

OpenShift Container Platform release 4.17.22 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:29834](https://access.redhat.com/errata/RHSA-2026:29834) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:29832](https://access.redhat.com/errata/RHBA-2026:29832) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.22 --pullspecs
```

### Known issues

- Currently, when you apply the `openshift-node-performance` `PerformanceProfile` with the RHEL non-Real Time kernel, timer migration is not enabled for the `kernel.timer_migration` setting. As a consequence, kernel timers such as the TCP timeout and keep-alive timers can remain stuck on CPUs assigned to latency-sensitive workloads, causing unwanted interruptions to those workloads. As a workaround, enable timer migration by using a TuneD profile to set the `kernel.timer_migration=1` `sysctl` parameter. For more information about configuring TuneD, see [Performance addons operator advanced configuration](https://access.redhat.com/solutions/5532341). ([OCPBUGS-88467](https://issues.redhat.com/browse/OCPBUGS-88467))

### Fixed issues

- Before this update, the `CertificateRevocationController` verified certificate revocation through the Key Attestation Service (KAS) load balancer, which routed each check to one pod. In high-availability (HA) deployments with three KAS replicas, a check could reach a pod that had loaded the updated trust bundle while other pods had not, causing premature state transitions in the revocation flow. As a consequence, the revocation flow could complete before all KAS pods were consistent. With this release, the controller verifies revocation status against each KAS pod directly at its IP address rather than through the load balancer. As a result, certificate revocation completes reliably in HA deployments because the controller confirms that all KAS pods have propagated the change. ([OCPBUGS-86040](https://issues.redhat.com/browse/OCPBUGS-86040))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:27044 - OpenShift Container Platform 4.17.21 fixed issues advisory

Issued: 23 June 2026

OpenShift Container Platform release 4.17.21 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:27044](https://access.redhat.com/errata/RHSA-2026:27044) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:27041](https://access.redhat.com/errata/RHBA-2026:27041) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.21 --pullspecs
```

### Enhancements

- With this update, the `chrony-wait.service` systemd service has been optimized to reduce node boot times. The service now creates a flag file when shutting down and checks its timestamp on startup. If the file was modified within the last hour, the service assumes minimal clock skew has occurred and skips the synchronization wait. As a result, nodes reach the `Ready` state approximately 24 seconds faster on Azure and 11 seconds faster on other platforms during reboots, improving cluster scaling and recovery times. ([OCPBUGS-88334](https://redhat.atlassian.net/browse/OCPBUGS-88334))

### Fixed issues

- Before this update, `NodeNetworkConfigurationPolicy` (NNCP) policies with captured names based on matched rules could erroneously capture and overwrite transient network profiles created by the `configure-ovs.sh` script in `/run/NetworkManager/system-connections/`. As a consequence, applying NNCP policies could break existing network configurations, particularly for bond interfaces, leaving nodes in a degraded state that would fail after reboot. With this release, NNCP policies only capture and modify network connections from `/etc/NetworkManager/system-connections/`, excluding transient runtime profiles. As a result, NNCP policies no longer interfere with Open vSwitch bridge configurations or other transient network setups. ([OCPBUGS-86998](https://redhat.atlassian.net/browse/OCPBUGS-86998))

- Before this update, the Machine Config Daemon (MCD) unnecessarily pulled and extracted the extensions container image during every operating system update, including initial node bootstrap, regardless of whether extensions were configured. As a consequence, this caused unnecessary network traffic and increased update times even when no extensions were in use. With this release, the MCD only pulls the extensions image when extensions are actually configured in the `MachineConfig` object. As a result, operating system updates complete more quickly and use less network bandwidth when extensions are not in use. ([OCPBUGS-88335](https://redhat.atlassian.net/browse/OCPBUGS-88335))

- Before this update, restoring a `VolumeSnapshot` request from the OpenShift Container Platform web console failed if the parent persistent volume claim (PVC) was deleted. This issue occurred because of the incomplete rendering of form fields. As a consequence, users could not restore a `VolumeSnapshot` request through the user interface after the parent PVC was removed. With this update, the console correctly renders the restore form fields regardless of the status of the parent PVC. As a result, users can successfully restore a `VolumeSnapshot` request from the OpenShift Container Platform web console even after deleting the parent PVC.([OCPBUGS-88358](https://redhat.atlassian.net/browse/OCPBUGS-88358))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:25187 - OpenShift Container Platform 4.17.20 fixed issues advisory

Issued: 16 June 2026

OpenShift Container Platform release 4.17.20 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:25187](https://access.redhat.com/errata/RHSA-2026:25187) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:25185](https://access.redhat.com/errata/RHBA-2026:25185) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.20 --pullspecs
```

### Fixed issues

- Before this update, virtual media provisioning could fail on servers such as the Cisco C845A M8. As a consequence, the Baseboard Management Controller (BMC) on this hardware reported a missing `TransferProtocolType` parameter in a non-standard way that the Redfish client library did not recognize, which prevented an automatic retry. Some virtual media slots on this hardware also did not support remote image mounting, and the provisioning service treated errors from those slots as unrecoverable rather than falling back to the next slot. With this release, the Redfish client library recognizes the non-standard error format, and the provisioning service skips unusable virtual media slots. As a result, virtual media-based deployments work reliably on this class of hardware. ([OCPBUGS-82294](https://redhat.atlassian.net/browse/OCPBUGS-82294))

- Before this update, when every service step could run entirely out-of-band (that is, there was no agent ramdisk), the conductor had already skipped the initial ramdisk boot. However, an internal flag still indicated that a ramdisk boot was allowed. As a consequence, steps that rebooted the node to finish their work could still trigger an agent ramdisk boot before that reboot, even though none of the steps required it. This issue caused Operators to identify an extra, unnecessary agent ramdisk boot during out-of-band service work that was disruptive and slower, such as when applying BIOS settings over the management interface. With this release, whenever all service steps are out-of-band-only, the conductor now sets that internal flag so the `no ramdisk needed` decision also applies consistently through the reboot-to-finish paths. As a result, the service-step flows do not pull in a spare agent boot. Instead, the node stays on the intended out-of-band path without the extra cycle. ([OCPBUGS-84370](https://redhat.atlassian.net/browse/OCPBUGS-84370))

- Before this update, binary data such as `JAR` or `JCEKS` keystores, was incorrectly decoded as UTF-8 text when `Secret` objects were edited through the {ocp} web console. This corrupted the binary values with replacement characters and rendered the files unusable. With this release, the web console now preserves base64-encoded binary data and passes it directly to the file input component without text conversion. Binary secret data remains intact when editing other fields in the same secret. ([OCPBUGS-85674](https://issues.redhat.com/browse/OCPBUGS-85674))

- Before this update, a race condition occurred between network namespace management and the optional container mount namespace separation in the rare instance when software on the host that was not within the OpenShift Container Platform cluster created network namespaces. As a consequence, pods became stuck and could not restart. With this release, the race condition is solved by initializing the network namespace infrastructure before the container mount namespace. ([OCPBUGS-86003](https://issues.redhat.com/browse/OCPBUGS-86003))

- Before this update, the `MachineSet` object scale sub-resource lacked a valid selector, which prevented autoscalers such as HPA and KEDA from scaling the `MachineSet` object. As a consequence, autoscalers requiring a selector failed. With this release, the `MachineSet` object exposes an active label selector on the scale sub-resource, which enables scaling using autoscalers such as HPA and KEDA that require the label selector to be populated. ([OCPBUGS-86493](https://issues.redhat.com/browse/OCPBUGS-86493))

- Before this update, when a user applied a `MachineConfig` parameter to install extensions, the Machine Config Operator (MCO) did not validate that all packages were installed. As a consequence, extension installation appeared to be successful, but packages were missing. If one or more packages were not present, the node, and subsequently the associated machine config pool, degraded. With this release, the MCO validates after the node reboot that all packages associated with your desired extension were successfully installed before reporting a successful update. ([OCPBUGS-86576](https://issues.redhat.com/browse/OCPBUGS-86576))

- Before this update, the macOS Option key was treated as a Meta key instead of a compose key in the pod terminal. As a consequence, characters that rely on Option key combinations, such as `@`, `{`, `}`, `|`, `\`, and `~`, could not be entered. With this release, the terminal correctly identifies macOS, so the Option key functions as a compose key as expected. ([OCPBUGS-86581](https://issues.redhat.com/browse/OCPBUGS-86581))

- Before this update, the router liveness probe used an HTTP backend check to monitor HAProxy health. As a consequence, when HAProxy reached its `maxconn` connection limit due to client traffic, the HTTP health check failed and the router pods unnecessarily restarted. With this release, the router liveness probe uses an HAProxy `admin` socket check instead of an HTTP backend check. As a result, router pods remain stable when HAProxy reaches its `maxconn` connection limit due to legitimate client traffic, preventing unnecessary restarts. ([OCPBUGS-87002](https://issues.redhat.com/browse/OCPBUGS-87002))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:23241 - OpenShift Container Platform 4.17.19 fixed issues advisory

Issued: 11 June 2026

OpenShift Container Platform release 4.17.19 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:23241](https://access.redhat.com/errata/RHSA-2026:23241) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:23239](https://access.redhat.com/errata/RHBA-2026:23239) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.19 --pullspecs
```

### Fixed issues

- Before this update, pagination controls were not present at mobile resolutions because PatternFly expected both top and bottom pagination controls to be used. With this release, pagination controls are present regardless of the mobile resolution. ([OCPBUGS-84967](https://redhat.atlassian.net/browse/OCPBUGS-84967))

- Before this update, the manila container storage interface (CSI) driver node plugin sometimes crashed on startup if the Network File System (NFS) CSI plugin socket was not yet available. For example, this issue sometimes occurred after a node reboot. With this release, the manila CSI node DaemonSet waits for the NFS plugin socket to be ready before starting the driver, which prevents crash loops due to transient startup ordering. ([OCPBUGS-85572](https://redhat.atlassian.net/browse/OCPBUGS-85572))

- Before this update, a change in the `controller-runtime` library in OpenShift Container Platform 4.21 caused logging to not be initialized for some of the controllers for the Operator. As a consequence, the Cluster Ingress Operator did not log controller initialization or reconciliation errors for the `gateway-labeler`, `gateway-service-dns`, and `gatewayclass` controllers. With this release, the Operator is updated to initialize logging for these controllers. As a result, the Operator logs initialization and reconciliation errors for these controllers. ([OCPBUGS-86027](https://issues.redhat.com/browse/OCPBUGS-86027))

- Before this update, the `python3-perf` RPM package was incorrectly pinned to an old version. As a result, the RPM package was being flagged by security scanners for including more than 400 outstanding CVEs because the `python-3-perf` RPM package was built from the kernel RPM package. With this release, the pinning issue is resolved. As a result, the scanning result is clean. ([OCPBUGS-86513](https://issues.redhat.com/browse/OCPBUGS-86513))

- Before this update, if an API server was temporarily unavailable because of an upgrade or network load, the `PerformanceProfile` status was not updated. As a consequence, the degraded condition might get stuck and never resolve, even after the cluster returned to a healthy state, because the Operator did not retry until the next reconcile event. With this release, the Operator schedules a retry of the status update until it succeeds, retrying approximately every 30 seconds. As a result, the stuck degraded status is temporary and is resolved automatically during the next retry. ([OCPBUGS-86809](https://issues.redhat.com/browse/OCPBUGS-86809))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:21709 - OpenShift Container Platform 4.17.18 fixed issues advisory

Issued: 02 June 2026

OpenShift Container Platform release 4.17.18 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:21709](https://access.redhat.com/errata/RHSA-2026:21709) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:21707](https://access.redhat.com/errata/RHBA-2026:21707) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.18 --pullspecs
```

### Fixed issues

- Before this update, shared key access was enabled on the cluster storage account, preventing it from being migrated to identity-based access to Microsoft Azure Storage. As a consequence, shared key access caused security concerns and prevented migration. With this release, shared key access is automatically disabled when using a managed identity, facilitating a seamless transition to identity-based access. As a result, disabling shared key access improves security. ([OCPBUGS-82068](https://issues.redhat.com/browse/OCPBUGS-82068))

- Before this update, the `HostFirmwareSetting` (HFS) resource was not applied when pre-provisioning single-node OpenShift while inspection was disabled. As a consequence, the HFS resource settings were not applied to single-node OpenShift in pre-provisioning scenarios where inspection was disabled. With this release, the Bare Metal Operator (BMO) correctly skips registration of the bare-metal host (BMH) when inspection is disabled. As a result, when you pre-provision single-node OpenShift, the HFS resource settings are properly applied when inspection is disabled. ([OCPBUGS-82141](https://issues.redhat.com/browse/OCPBUGS-82068))

- Before this update, when you configured networking with the `agent-tui` parameter during an Assisted Installer workflow, the `NetworkManager` keyfiles created in that session were not automatically passed to the CoreOS installation program. As a consequence, the installation program could not identify the keyfiles as manually created configurations and the network configurations set up through the `agent-tui` parameter during installation did not persist into the installed OS. This issue caused nodes to have missing or incorrect network settings after the cluster was deployed. With this release, the agent detects manually-created `NetworkManager` keyfiles by comparing their modification times against the `agent-tui` start time (derived from the birth time of the `/var/log/agent` parameter). When these keyfiles are found, the `--copy-network` command is automatically appended to the CoreOS installation program arguments, which ensures the configurations are passed on to the installed system. ([OCPBUGS-85041](https://issues.redhat.com/browse/OCPBUGS-85041))

- Before this update, when Prometheus was configured to scrape targets using client Transport Layer Security (TLS) certificates without a certificate authority (CA), rotating the client certificates caused Prometheus to crash with a `SIGSEGV` panic. Kubernetes restarted the pod, but Prometheus was down during that time. With this update, Prometheus correctly handles client certificate rotation when no CA is configured, preventing the crash and ensuring continuous metric collection. ([OCPBUGS-86250](https://issues.redhat.com/browse/OCPBUGS-86250))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:20034 - OpenShift Container Platform 4.17.17 fixed issues advisory

Issued: 26 May 2026

OpenShift Container Platform release 4.17.17 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:20034](https://access.redhat.com/errata/RHSA-2026:20034) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:20032](https://access.redhat.com/errata/RHBA-2026:20032) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.17 --pullspecs
```

### Fixed issues

- Before this update, init containers in Tekton Pipelines finished too quickly for CRI-O to capture exit codes, causing intermittent failures in high-performance environments. As a consequence, these non-deterministic pipeline failures occurred. With this release, there is an improvement in the exit code handling of CRI-O for fast-completing init containers. As a result, high-performance Tekton Pipelines no longer intermittently fail due to non-deterministic exit code issues in init containers. ([OCPBUGS-82142](https://issues.redhat.com/browse/OCPBUGS-82142))

- Before this update, control plane upgrades could not proceed in hosted control planes clusters with zero compute nodes. As a consequence, control plane upgrades failed, preventing application of critical security patches. With this release, the control plane upgrade with zero compute nodes issue is fixed in the Cluster Network Operator (CNO). As a result, this update applies critical updates and prevents outdated open virtual network (OVN) control plane images. ([OCPBUGS-84169](https://redhat.atlassian.net/browse/OCPBUGS-84169))

- Before this update, a validation error occurred during user account creation, which assigned incorrect roles to new accounts. As a consequence, affected users could not access restricted cluster resources. With this release, the account creation process validates user inputs correctly. As a result, the system assigns the correct permissions to user accounts upon creation, users can now access their authorized resources. ([OCPBUGS-85270](https://redhat.atlassian.net/browse/OCPBUGS-85270))

- Before this update, a wrong layer hierarchy occurred in the topology visual connector. As a consequence, the layer hierarchy prevented users from dragging and creating new visual connectors between resources. With this release, the topology connector renders a proper layer hierarchy wrapping. As a result, users can now create visual connectors between resources in the **Topology** view. ([OCPBUGS-85520](https://redhat.atlassian.net/browse/OCPBUGS-85520))

- Before this update, a new cluster configured with a custom service account issuer incorrectly used the default issuer for the first 24 hours. As a consequence, application deployments failed during this 24-hour window because the applications could not obtain valid security tokens. With this release, the custom service account issuer is applied immediately upon cluster creation. As a result, service account tokens now generate correctly, allowing applications to deploy successfully without delay. ([OCPBUGS-85563](https://redhat.atlassian.net/browse/OCPBUGS-85563))

- Before this update, the `Konnectivity` component of hosted control planes failed to add specific AWS ISO regions to the `NO_PROXY` list. As a consequence, the proxy routed cluster communication with these AWS domains instead of sending it directly, causing connectivity issues. With this release, `Konnectivity` component automatically adds AWS ISO domains to the `NO_PROXY` list of the Ingress Operator. As a result, this update resolves AWS ISO domain connectivity issues, enabling direct communication for the required endpoints. ([OCPBUGS-85781](https://redhat.atlassian.net/browse/OCPBUGS-85781))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:17474 - OpenShift Container Platform 4.17.16 fixed issues advisory

Issued: 19 May 2026

OpenShift Container Platform release 4.17.16 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:17474](https://access.redhat.com/errata/RHSA-2026:17474) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:17472](https://access.redhat.com/errata/RHBA-2026:17472) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.16 --pullspecs
```

### Known issues

- Booting the `Baremetalhost` object into the correct operating system repeatedly fails on certain Baseboard Management Controller (BMC) firmware versions because the SuperMicro ARS-111GL-NHR server boots into an existing hard drive instead of virtual media. This issue is caused by an unusual change of boot device names between `CD` and `USB CD` across firmware versions. As a consequence, the node inspection might fail. In this situation, try updating to the latest BMC and BIOS firmware or manually setting the `BootSourceOverrideTarget` parameter to `USB CD` instead of `CD` to successfully boot the node from the correct virtual media. ([OCPBUGS-82298](https://issues.redhat.com/browse/OCPBUGS-82298))

### Fixed issues

- Before this update, when going into holdover a new data set was defined for the `ts2phc` command as it started reporting offsets, which did not meet the minimum number of samples. As a consequence, the PTP Operator incorrectly reported a `FREERUN` clock state immediately. With this release, when going into holdover the offset is calculated based on the slope defined by the holdover thresholds. As a result, the offset steadily increases until it goes over the threshold. The clock state correctly transitions from `HOLDOVER` to `HOLDOVER OUT-OF-SPEC` and finally to `FREERUN`. ([OCPBUGS-77473](https://issues.redhat.com/browse/OCPBUGS-77473))

- Before this update, IBM Cloud was unable to process new `SecurityGroup` rule types such as `any` and older versions of the Software Development Kit (SDK) for the Virtual Private Cloud (VPC) could not deserialize a VPC with these new types. As a consequence, the installation program could not set up a new VPC or use an existing VPC with the `any` protocol type. With this release, the SDK for the VPC is updated to support the deserialization of the new types. As a result, the `SecurityGroup` rule bug is resolved and the installation program can create or use a VPC with the new `SecurityGroup` rule types. ([OCPBUGS-84225](https://redhat.atlassian.net/browse/OCPBUGS-84225))

- Before this update, a race condition in the container stop path could have caused CRI-O to panic with a "send on closed channel" message when a second `StopContainer` call arrived after the first had already completed and closed the internal stop channel. As a consequence, the CRI-O process crashed, potentially leaving pods stuck in a terminating state. With this release, a `stopDone` guard is added to the `WaitOnStopTimeout` method so that it returns early after the stop life cycle is complete. As a result, concurrent `StopContainer` calls do not cause a panic by sending on a closed channel. ([OCPBUGS-84922](https://redhat.atlassian.net/browse/OCPBUGS-84922))

- Before this update, pagination controls were not present at mobile resolutions because PatternFly expected both top and bottom pagination controls to be used. With this release, pagination controls are present regardless of the mobile resolution. ([OCPBUGS-84967](https://redhat.atlassian.net/browse/OCPBUGS-84967))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:16162 - OpenShift Container Platform 4.17.15 fixed issues advisory

Issued: 13 May 2026

OpenShift Container Platform release 4.17.15 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:16162](https://access.redhat.com/errata/RHBA-2026:16162) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:16154](https://access.redhat.com/errata/RHBA-2026:16154) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.15 --pullspecs
```

### Fixed issues

There are no notable fixed issues in this release.

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:13813 - OpenShift Container Platform 4.17.14 fixed issues advisory

Issued: 7 May 2026

OpenShift Container Platform release 4.17.14 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:13813](https://access.redhat.com/errata/RHBA-2026:13813) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:13810](https://access.redhat.com/errata/RHBA-2026:13810) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.14 --pullspecs
```

### Fixed issues

There are no notable fixed issues in this release.

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:12097 - OpenShift Container Platform 4.17.13 fixed issues

Issued: 5 May 2026

OpenShift Container Platform release 4.17.13 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:12097](https://access.redhat.com/errata/RHBA-2026:12097) advisory. The RPM packages that are included in the update are provided by the [RHSA-2026:12092](https://access.redhat.com/errata/RHSA-2026:12092) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.13 --pullspecs
```

### Fixed issues

- Before this update, an `ovnkube-controller` restart, typically occurring during a cluster upgrade, would trigger the removal of DHCP options for User Defined Networks (UDN). This caused Virtual Machine (VM) IP addresses on the primary UDN interface to be lost once the DHCP lease timed out, as the controller failed to distinguish between its own leases and those of other controllers. With this release, the default network controller has been updated to ensure it does not inadvertently remove DHCP options belonging to external network controllers. ([OCPBUGS-81634](https://redhat.atlassian.net/browse/OCPBUGS-81634))

- Before this update, when multiple Identity Providers (IdPs) were configured, a communication failure with any single provider would cause the entire configuration set to roll back to its previous state. This prevented the rollout of valid updates if a subset of IdPs was unreachable or unresponsive. With this release, communication issues with an individual IdP no longer block the deployment of the broader configuration. ([OCPBUGS-81677](https://redhat.atlassian.net/browse/OCPBUGS-81677))

- Before this update, a synchronization failure occurring after a disk-to-mirror operation caused the `ClusterCatalog`, `CatalogSource`, and `UpdateService` resources to generate an empty status field. This lack of data created a significant gap in observability, preventing administrators from verifying resource health and causing downstream automation to stall as it waited for valid status conditions. With this release, the reconciliation logic has been corrected to ensure status metadata is properly captured and applied during the mirroring process. ([OCPBUGS-81743](https://issues.redhat.com/browse/OCPBUGS-81743))

- Before this update, certificate rotation by the `service-ca` controller was not automatically detected by the `cluster-monitoring-operator` object, causing pods to continue using expired certificates. As a consequence, users experienced monitoring Operator failure due to expired `service-ca` certificates. With this release, the monitoring Operator now watches for secret changes of `service-ca` certificates, triggering deployment updates to restart pods. As a result, the monitoring Operator now automatically restarts pods with new certificates after `service-ca` rotation. ([OCPBUGS-82037](https://redhat.atlassian.net/browse/OCPBUGS-82037))

- Before this update, the `cluster-ingress-operator` object failed to correctly set the `trustBundleName` argument when deploying Istio, preventing multiple Istio instances from running simultaneously within the cluster. With this release, the configuration is correctly applied during deployment, enabling interoperability between different Istio instances. ([OCPBUGS-82544](https://redhat.atlassian.net/browse/OCPBUGS-82544))

- Before this update, the `machine-config-controller` used inflated leader election timings on single-node OpenShift clusters, causing a 5–6 minute delay in acquiring leases after a non-graceful reboot. This lag stalled `MachineConfig` rendering and pool status updates. With this release, the controller uses default leader election settings on single-node OpenShift, reducing lease acquisition time by over 50% and allowing operations to resume promptly after a node recovery. ([OCPBUGS-83390](https://redhat.atlassian.net/browse/OCPBUGS-83390))

- Before this update, the Machine Config Operator (MCO) only enabled `systemd` units that contained explicit content, filtering out those without it. This prevented `systemd` units provided by extensions from being enabled when a `MachineConfig` object with `enabled: true` was applied after the extension was installed. With this release, the MCO has been modified to enable any `systemd` unit that either has content or an existing unit file, ensuring that extension-provided `systemd` units are correctly detected and enabled regardless of whether they are currently loaded. ([OCPBUGS-83874](https://redhat.atlassian.net/browse/OCPBUGS-83874))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:10088 - OpenShift Container Platform 4.17.12 fixed issues

Issued: 28 April 2026

OpenShift Container Platform release 4.17.12 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:10088](https://access.redhat.com/errata/RHBA-2026:10088) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:10086](https://access.redhat.com/errata/RHBA-2026:10086) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.12 --pullspecs
```

### Enhancements

- In OpenShift Container Platform release 4.17.12 and later, you can limit the duration of Kubernetes events by setting the `eventTTLMinutes` property. Previously, that etcd feature was listed as a Technology Preview feature. The feature is now generally available for OpenShift Container Platform release 4.17.12 and later. ([OCPBUGS-83858](https://redhat.atlassian.net/browse/OCPBUGS-83858))

### Fixed issues

- Before this update, Google Cloud Internal Load Balancers (ILBs) failed to provision when node names were configured as fully qualified domain names (FQDNs). With this update, the filtering logic is corrected. As a consequence, Google Cloud ILBs now provision successfully when node names are FQDNs. ([OCPBUGS-83615](https://redhat.atlassian.net/browse/OCPBUGS-83615))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:8424 - OpenShift Container Platform 4.17.11 fixed issues

Issued: 21 April 2026

OpenShift Container Platform release 4.17.11 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:8424](https://access.redhat.com/errata/RHBA-2026:8424) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:8419](https://access.redhat.com/errata/RHBA-2026:8419) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.11 --pullspecs
```

### Enhancements

- With this release, the Insights Operator now collects the `opentelemetrycollectors.opentelemetry.io` custom resource to improve data retrieval efficiency and system performance.

  To maintain security and prevent the collection of sensitive information, the Insights Operator applies the following constraints:

  - Resource Limit: The Insights Operator collects a maximum of five OpenTelemetry Collector custom resources from the cluster.

  - Data Masking: The Insights Operator retains only the service subsection of the `spec.config` field. It omits receivers, exporters, and other pipeline configuration details.

    These improvements allow OpenShift Container Platform to better analyze the efficiency of the data gathering process and provide more precise environment insights. ([OCPBUGS-79534](https://redhat.atlassian.net/browse/OCPBUGS-79534))

### Fixed issues

- Before this update, creating an Open Source Service Mesh (OSSM) subscription outside the `openshift-operators` namespace caused a conflict with the `AllNamespace` Operator design. As a result, users encountered duplicate OSSM subscriptions. With this update, the Cluster Ingress Operator no longer creates second OSSM subscriptions in non-default namespaces, improving subscription management. ([OCPBUGS-76609](https://redhat.atlassian.net/browse/OCPBUGS-76609))

- Before this update, an incorrect subnet configuration in the `metal3-static-ip-set` YAML file when switching from a managed to an unmanaged provisioning network prevented users from creating routes with an unmanaged provisioning network. With this update, the `metal3-static-ip-set` YAML file sets the correct subnet for an unmanaged provisioning network, resolving the issue and enabling successful route creation. ([OCPBUGS-78580](https://redhat.atlassian.net/browse/OCPBUGS-78580))

- Before this update, `kube-apiserver` rollouts in user clusters with encrypted etcd caused TCP Reset (RST) storms, resulting in application pod traffic drops. With this update, the issue is resolved, and `kube-apiserver` rollouts no longer cause traffic drops in encrypted clusters, improving service stability. ([OCPBUGS-81475](https://redhat.atlassian.net/browse/OCPBUGS-81475))

- Before this update, missing `itemsPerPage` and `perPageSuffix` properties in internationalization prevented the translation of pagination strings. As a consequence, users experienced untranslated pagination controls. With this update, the pagination component strings are properly internationalized. As a result, pagination strings are translated correctly, improving the localized user experience in the OpenShift Container Platform Console. ([OCPBUGS-81714](https://redhat.atlassian.net/browse/OCPBUGS-81714))

- Before this update, Hypershift hosted clusters in AWS ISO regions failed to honor Amazon Machine Image (AMI) overrides in `NodePool` specifications, causing end users to experience failure when deploying node pools due to incorrect AMI usage. With this update, Hypershift now honors AWS AMI overrides in `NodePool` specifications, enabling consistent node pool deployments in ISO regions. ([OCPBUGS-81745](https://redhat.atlassian.net/browse/OCPBUGS-81745))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:7245 - OpenShift Container Platform 4.17.10 fixed issues and security update

Issued: 14 April 2026

OpenShift Container Platform release 4.17.10 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:7245](https://access.redhat.com/errata/RHSA-2026:7245) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:7240](https://access.redhat.com/errata/RHBA-2026:7240) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.10 --pullspecs
```

### Fixed issues

- Before this update, switching between dynamic plugin tabs on different resource detail pages caused the OpenShift Container Platform web console to error and freeze. This occurred on pages with custom horizontal tabs, such as virtual machines or storage classes. With this update, the web console correctly loads plugin components. Navigation between these tabs now works as expected without interruptions.([OCPBUGS-77246](https://redhat.atlassian.net/browse/OCPBUGS-77246))

- Before this update, when a new node joined a cluster, the synchronization process was delayed because the system only checked for updates periodically. As a consequence, the synchronization is delayed for up to 15 minutes. With this update, the `global-pull-secret-syncer` tool is triggered the moment the cluster management layer identifies the new node. As a result, the synchronization process begins as soon as the node is ready, significantly reducing the wait time. ([OCPBUGS-77966](https://redhat.atlassian.net/browse/OCPBUGS-77966))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:6561 - OpenShift Container Platform 4.17.9 fixed issues advisory

Issued: 08 April 2026

OpenShift Container Platform release 4.17.9 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:6561](https://access.redhat.com/errata/RHBA-2026:6561) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:6557](https://access.redhat.com/errata/RHBA-2026:6557) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.9 --pullspecs
```

### Enhancements

This release contains the following enhancement:

- This release introduces support for the CRI-O ExecCPUAffinity feature, which protects latency-sensitive workloads from performance degradation. This enhancement allows the `PerformanceProfile` to automatically pin `oc exec` and `oc shell` processes to a designated CPU within the container-allocated set, preventing them from interfering with workload CPUs.

  This feature is enabled by default for `Guaranteed` Quality of Service (QoS) pods with whole-integer CPU requests and requires no additional configuration. This improvement ensures a more stable environment for high-performance applications by isolating execution processes. If necessary, you can disable this feature per profile by adding the `performance.openshift.io/exec-cpu-affinity: "disable"` annotation to the `PerformanceProfile`. For more information, see [How ExecCPUAffinity prevents latency spikes from exec operations](../scalability_and_performance/cnf-tuning-low-latency-nodes-with-perf-profile.xml#cnf-exec-cpu-affinity_cnf-tuning-low-latency-nodes-with-perf-profile).

### Fixed issues

- Before this update, if you specified using a managed Red Hat OpenStack Platform (RHOSP) Load Balancer, the validation failed when the virtual IP (VIP) was in the `MachineNetwork` allocation pool. With this release, the validation does not fail when you specify using a managed RHOSP Load Balancer. ([OCPBUGS-64603](https://redhat.atlassian.net/browse/OCPBUGS-64603))

- Before this update, the `spec.externallyProvisioned` field could not be changed after a bare-metal host (BMH) was created. As a consequence, hosts that needed hardware inspection before being handed off to an external provisioner (such as the image-based installer for O-RAN deployments) could not follow the required workflow (inspect first with the\`externallyProvisioned\`field set to `false`, then switch to the `externallyProvisioned` field set to `true`). With this update, the validating webhook permits changing the value of the `spec.externallyProvisioned` parameter from `false` to `true` when the host is in the `Available` state (that is, after the inspection has completed). As a result, workflows are enabled where the Bare Metal Operator (BMO) performs hardware inspection to gather CPU, memory, disk, and NIC details, and then an external tool handles provisioning. Changing the value from `true` to `false` is still blocked, and enabling the field in any state other than `Available` is also rejected. ([OCPBUGS-65683](https://redhat.atlassian.net/browse/OCPBUGS-65683))

- Before this update, the Operator Lifecycle Manager (OLM) installation flow incorrectly displayed Google Cloud-specific variables for Operators, such as the Kiali Operator, that did not have the `token-auth-gcp:true` annotation. As a consequence, you were prompted to provide unnecessary Google Cloud Workload Identity parameters during Operator installation, which caused confusion and potential misconfiguration. With this release, the console installation logic correctly respects the absence of the `token-auth-gcp` annotation and suppresses the Google Cloud-specific configuration fields accordingly. As a result, the installation flow correctly identifies when the Google Cloud-specific authentication is not required, which provides a streamlined and accurate setup experience. ([OCPBUGS-77000](https://redhat.atlassian.net/browse/OCPBUGS-77000)) and ([OCPBUGS-77013](https://redhat.atlassian.net/browse/OCPBUGS-77013))

- Before this update, the egress IP address was incorrectly assigned to the br-ex bridge when you configured additional interfaces. This issue caused egress IP address assignment conflicts and routing issues with unexpected traffic paths. With this release, the egress IP address is not assigned to the br-ex bridge. As a result, the egress IP address is correctly assigned to the secondary interface, which resolves routing conflicts. ([OCPBUGS-77257](https://redhat.atlassian.net/browse/OCPBUGS-77257))

- Before this update, when you used an outdated version of the\`vpc-go-sdk\` parameter that could not process `any` Security Group (SG) Rules prevented the Messaging Application Programming Interface (MAPI) from creating new machines. As a consequence, older IBM Cloud SDK versions that could not process SG Rules with the 'any' protocol caused new machines to get stuck during provisioning. With this release, the IBM Cloud `vpc-go-sdk` parameter is updated to handle the 'any' protocol in SG Rules. As a result, new machines can be created in IBM Cloud because they do not get stuck during provisioning. ([OCPBUGS-77445](https://redhat.atlassian.net/browse/OCPBUGS-77445))

- Before this update, after you killed the `cloud-event-process` process on the sidecar of the `linuxptp-daemon` pod with the boundary clock (BC) configuration, the clock class was missing. As a consequence, you could not recover the clock class unless you restarted the `linuxptp-daemon` pod. With this release, the clock class can be recovered quickly after you restart the `cloud-event-process` process. ([OCPBUGS-77871](https://redhat.atlassian.net/browse/OCPBUGS-77871))

- Before this update, when you created snapshots of large Microsoft Azure UltraSSD_LRS or PremiumV2_LRS persistent volumes, the snapshots might have failed because of a hard-coded 10-minute timeout in the CSI driver. This timeout was insufficient for the Azure background copy process on large disks. With this release, the Azure Disk CSI driver supports instant access snapshots, which are configurable in the `instantAccessDurationMinutes` parameter (60-300 minutes) in the `VolumeSnapshotClass` parameter. As a result, snapshots on large volumes are successfully created. ([OCPBUGS-78012](https://redhat.atlassian.net/browse/OCPBUGS-78012))

- Before this update, DNS name rules in the `EgressFirewall` custom resource (CR) were not working correctly when an error was encountered during DNS name resolution or a zero TTL value was returned by the DNS name server. For both scenarios, the next lookup occurred only after 30 minutes. However, these scenarios could be transient and might have gotten resolved well before the next lookup. With this release, the lookup occurs every five seconds when an error is encountered during DNS name resolution or a zero TTL value is returned by the DNS name server. When an error is encountered during the DNS lookup, the lookup occurs with an exponential backoff after 10 retries, with the maximum backoff time capped at two minutes. ([OCPBUGS-78094](https://redhat.atlassian.net/browse/OCPBUGS-78094))

- Before this update, nodes with dynamic system reserved allocation enabled, including all workers installed in 4.21 and later, could not scale down if the node only had 8 GiB of memory, the documented minimum supported worker size for OpenShift Container Platform. With this release, the memory reservation scaling reserves only 1 GiB of the first 8 GiB, 6% of the next 120 GiB, and 2% of all remaining memory. As a result, nodes as small as 8 GiB are properly removed through autoscaling. ([OCPBUGS-78201](https://redhat.atlassian.net/browse/OCPBUGS-78201))

- Before this update, the pagination state persisted incorrectly when switching namespaces. As a consequence, empty tables were displayed. With this release, the pagination resets to **page 1** when switching namespaces while keeping the items-per-page preference. ([OCPBUGS-78599](https://redhat.atlassian.net/browse/OCPBUGS-78599))

- Before this update, an invalid namespace on the **Search** page was being passed through to each resource list component when **All Projects** was selected from the project selector. As a consequence, each list component displayed a 404 error. With this release, the **Search** page is updated so that it no longer passes a namespace through to these components when **All Project** is selected in the project selector. As a result, the list components do not display a 404 error. ([OCPBUGS-78799](https://redhat.atlassian.net/browse/OCPBUGS-78799))

- Before this update, Baremetal Operator’s virtual media baseboard management controller (BMC) drivers required the `bootMACAddress` parameter for inspection, making it impossible to perform automatic MAC discovery. As a consequence, you were required to manually specify MAC addresses to inspect a bare-metal host (BMH) configured with virtual media based provisioning. With this release, the virtual media BMC drivers make the `bootMACAddress` parameter optional for hardware inspection. As a result, virtual media BMC BMHs can now be successfully created and inspected without requiring the `bootMACAddress` parameter, making it possible to discover MAC addresses automatically (for example, for use with O-Cloud Manager). Note that the `bootMACAddress` parameter is still required in install-config, installer-provisioned infrastructure installations and assisted-installer installations. ([OCPBUGS-78835](https://redhat.atlassian.net/browse/OCPBUGS-78835))

- Before this update, when you clicked the **Import to console** action on an OpenShift Container Platform Lightspeed YAML code block which was generated as part of the AI response, the action correctly redirected to the YAML import page, but the editor was not pre-populated with the YAML code block. With this release, the code block is correctly populated. ([OCPBUGS-79035](https://redhat.atlassian.net/browse/OCPBUGS-79035))

- Before this update, the Catalog Operator pod failed during the single-node OpenShift cluster install. With this release, the nil pointer dereference in the `sortUnpackJobs` parameter when sorting non-failed jobs is fixed. As a result, the Catalog Operator pod does not fail during the cluster install. ([OCPBUGS-79400](https://redhat.atlassian.net/browse/OCPBUGS-79400))

- Before this update, the keyboard shortcut navigation on the **Name text** filter was removed as part of the table update. With this release, the keyboard shortcut is restored. ([OCPBUGS-79533](https://redhat.atlassian.net/browse/OCPBUGS-79533))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:5926 - OpenShift Container Platform 4.17.8 fixed issues advisory

Issued: 31 March 2026

OpenShift Container Platform release 4.17.8 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:5926](https://access.redhat.com/errata/RHBA-2026:5926) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:5920](https://access.redhat.com/errata/RHBA-2026:5920) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.8 --pullspecs
```

### Enhancements

- With this update, support for the `kubevirt-csi-driver` on non-hosted control plane nested clusters using OpenShift Virtualization Virtual Machines (VMs) has been added through manual mapping annotations. The new manual mapping annotations are:

  - `csi.kubevirt.io/infra-vm-name` - the VirtualMachine name on the infra cluster representing the nested cluster’s node

  - `csi.kubevirt.io/infra-vm-namespace` - the namespace name on the infra cluster that the VMs (representing the nested cluster’s nodes) are running at

  ([OCPBUGS-79038](https://redhat.atlassian.net/browse/OCPBUGS-79038))

### Known issues

- On certain Telecom Grandmaster (T-GM) systems, an OpenShift Container Platform node reboot can trigger a change in the Global Navigation Satellite System (GNSS) device name. This prevents the T-GM from achieving a locked state because the configuration points to a static, stale device path. To workaround this problem, omit the `ts2phc.nmea_serialport` setting from the `ts2phcConf` section of the `PtpConfig` resource. ([OCPBUGS-77750](https://redhat.atlassian.net/browse/OCPBUGS-77750))

### Fixed issues

- Before this update, secrets containing a mix of text and binary values would trigger a runtime error in the edit form because the `stringData` initialization logic returned null when encountering any binary data. With this release, the system has been updated to skip binary fields during `stringData` initialization while preserving text fields. This ensures that mixed-type secrets can now be edited seamlessly without causing application crashes. ([OCPBUGS-77251](https://redhat.atlassian.net/browse/OCPBUGS-77251))

- Before this update, Red Hat OpenShift Service on AWS Hosted Control Plane (HCP) would continuously attempt to retag Elastic Block Store (EBS) volumes during creation and resync events even if the correct tags were already present, leading to `UnauthorizedOperation` errors in CloudWatch due to insufficient permissions for modifying existing volumes. With this release, the `EBSVolumeTagsController` has been updated to implement `idempotent` tagging logic to verify the current state of existing volumes. If a provisioned volume’s tags already match the target state, the controller skips the update step. ([OCPBUGS-78115](https://redhat.atlassian.net/browse/OCPBUGS-78115))

- Before this update, the 60-minute timeout for cluster-managed networking on bare-metal hardware was insufficient, causing control plane nodes to fail joining the bootstrap node and leading to installation failures. With this release, the timeout has been increased from 60 minutes to 90 minutes, improving installation reliability for bare-metal installations. ([OCPBUGS-78241](https://redhat.atlassian.net/browse/OCPBUGS-78241))

- Before this update, the use of deprecated Kubernetes APIs generated significant unnecessary log noise within Prometheus, cluttering monitoring dashboards with redundant warnings. With this release, these deprecated API calls have been mitigated to reduce the log output to only one error. ([OCPBUGS-78581](https://redhat.atlassian.net/browse/OCPBUGS-78581))

- Before this update, the cluster autoscaler processed paused node groups as if they were active, which could lead to the wrong nodes being deleted. With this release, the cluster autoscaler identifies paused node groups and does not act upon them, preventing incorrect node deletion. ([OCPBUGS-78684](https://redhat.atlassian.net/browse/OCPBUGS-78684))

- Before this update, the Cloud Controller Manager (CCM) attempted to create a Red Hat OpenStack Platform (RHOSP) `LoadBalancer` client regardless of whether the Octavia service was enabled on the openstack cloud, causing CCM pods to crash with `Failed to create an OpenStack LoadBalancer client` during the OpenStack installer-provisioned infrastructure cluster installation and leading to a deployment failure. With this release, the CCM properly handles OpenStack clusters without the Octavia service enabled, allowing deployments to succeed. ([OCPBUGS-78696](https://redhat.atlassian.net/browse/OCPBUGS-78696))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:5174 - OpenShift Container Platform 4.17.7 fixed issues advisory

Issued: 24 March 2026

OpenShift Container Platform release 4.17.7 is now available. The list of fixed issues that are included in the update is documented in the [RHSA-2026:5174](https://access.redhat.com/errata/RHSA-2026:5174) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:5147](https://access.redhat.com/errata/RHBA-2026:5147) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.7 --pullspecs
```

### Fixed issues

- Before this update, pagination titles in the console UI were not marked for translation when the user interface language was set to non-English. As a consequence, the user interface text remained in English, causing confusion for non-English users. With this release, pagination titles are marked for translation in the `DataView` object. As a result, pagination titles support translation, improving user experience in non-English OCP consoles. ([OCPBUGS-76387](https://issues.redhat.com/browse/OCPBUGS-76387))

- Before this release, creating a hosted cluster with a node port publishing strategy, specifying a port outside the Kubernetes `ServiceNodePortRange` was silently accepted during cluster creation. As a consequence, the cluster installation was stuck with three pods and in the hosted cluster namespace. With this release, a fix added an early validation for `NodePort.Port` against the cluster’s configured `ServiceNodePortRange`, rejecting invalid values with a clear error message indicating the allowed range. As a result, users receive an immediate validation error when specifying a node port outside the acceptable range, preventing stuck cluster installations. ([OCPBUGS-77456](https://issues.redhat.com/browse/OCPBUGS-77456))

- Before this update, the icon was not displayed in the **Status** column due to missing icon rendering in specific plugin statuses. This affected the user’s ability to visually identify plugin status. With this release, the icon is added to the **Status** column for loaded, pending, and failed plugin states. As a result, the icon is now displayed in the **Status** column for all plugins, enhancing the visual experience. ([OCPBUGS-77561](https://issues.redhat.com/browse/OCPBUGS-77561))

- Before this update, the hosted control planes Operator created Agent pods with insufficient memory limits, causing crashes on large clusters. As a consequence, the Agent CAPI-provider pod crashed due to insufficient memory limits on big clusters. With this release, memory limits for the Agent CAPI provider in the hosted control planes Operator are increased. As a result, Agent pods do not crash due to memory limits, improving cluster stability. ([OCPBUGS-77647](https://issues.redhat.com/browse/OCPBUGS-77647))

- Before this update, the etcd Operator randomly removed control plane nodes, causing duplication and potential cluster downtime. As a consequence, user experience was disrupted, leading to a potential loss of control plane nodes in the etcd cluster. With this release, the etcd Operator prioritizes removing members in the same failure domain index, reducing potential duplication and improving cluster stability. As a result, the etcd Operator ensures the control plane remains stable with three nodes, preventing potential service disruptions. ([OCPBUGS-77921](https://issues.redhat.com/browse/OCPBUGS-77921))

- Before this update, an ordering issue in the hosted cluster controller’s reconcile loop caused a deadlock during z-stream updates, stalling cluster provisioning and causing Azure Red Hat OpenShift hosted control planes to fail. With this release, the deadlock during initial provisioning is resolved by updating Control Plane Operator (CPO) deployment before secret fetching. As a result, seamless cluster creation is enabled. ([OCPBUGS-78473](https://issues.redhat.com/browse/OCPBUGS-78473))

- Before this update, the catalog image version cap in `images.go` prevented the use of OpenShift Container Platform 4.21 images. As a consequence, hosted clusters on OpenShift Container Platform 4.21 and later were using OpenShift Container Platform 4.20 catalog images, causing compatibility issues. With this release, the catalog image version cap is updated to OpenShift Container Platform 4.21 in `support/catalogs/images.go`. As a result, hosted clusters on OpenShift Container Platform 4.21 and later use OpenShift Container Platform 4.21 catalog images, improving compatibility and functionality. ([OCPBUGS-78484](https://issues.redhat.com/browse/OCPBUGS-78484))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:4420 - OpenShift Container Platform 4.17.6 fixed issues

Issued: 17 March 2026

OpenShift Container Platform release 4.17.6 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:4420](https://access.redhat.com/errata/RHBA-2026:4420) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:4416](https://access.redhat.com/errata/RHBA-2026:4416) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.6 --pullspecs
```

### New features

- KMS v2 support for etcd encryption (Technology Preview)

  You can now use the Kubernetes KMS v2 interface to encrypt etcd data, including secrets, config maps, and OAuth tokens, using keys managed by an external Key Management Service (KMS). This Technology Preview release integrates with the HashiCorp Vault KMS plugin to offload encryption key storage and lifecycle management to an external Vault instance. This is a Technology Preview feature.

  For more information about Technology Preview feature support, see [Technology Preview Features - Scope of Support](https://access.redhat.com/support/offerings/techpreview).

### Known issues

- In some Microsoft Azure configurations (Azure private, public Azure OpenShift Container Platform, and private Azure OpenShift Container Platform), outbound connectivity is achieved through outbound rules that are connected to the backend address pool of the primary IP address of the VM network interface controller (NIC). Before this update, the Egress IP address was added to the public load balancer backend address pool when an `OutBoundRule` parameter was not specified. The Egress IP addresses are no longer added to the public load balancer backend pool for any OpenShift Container Platform cluster hosted on Azure, regardless of the existence of an `OutBoundRule` parameter. As a result, Egress IP addresses will have no outbound connectivity except for the infrastructure subnet in an Azure OpenShift Container Platform cluster. ([OCPBUGS-77154](https://redhat.atlassian.net/browse/OCPBUGS-77154))

### Fixed issues

- Before this update, the minimal collection profile did not include the `kube_pod_labels` metric. As a consequence, the status for the control plane was displayed as `unknown` on the web console. With this release, the `kube_pod_labels` metric is included. As a result, the displayed status for the control plane is correct. ([OCPBUGS-74425](https://redhat.atlassian.net/browse/OCPBUGS-74425))

- Before this update, the `IngressControllerDynamicConfigurationManager` feature gate was temporarily removed from the `TechPreviewNoUpgrade` feature set while a critical defect was being resolved. As a consequence, the dynamic configuration manager feature of the router was not available even as a `TechPreviewNoUpgrade` feature. With this release, the `IngressControllerDynamicConfigurationManager` feature gate is added back to the `TechPreviewNoUpgrade` feature set. As a result, the OpenShift Container Platform router includes the dynamic configuration manager option on clusters that enable the `TechPreviewNoUpgrade` feature set. ([OCPBUGS-76408](https://redhat.atlassian.net/browse/OCPBUGS-76408))

- Before this update, control plane nodes with a root partition larger than 300 GB caused a boot failure of the nodes and stopped the cluster installation. With this release, the boot failure does not occur and the cluster installation is not stopped. ([OCPBUGS-77536](https://redhat.atlassian.net/browse/OCPBUGS-77536))

- Before this update, the `tmpfs` volume that stored the ostree image on the bootstrap node was too small to contain the entire image for the ppc64le architecture. With this release, the `tmpfs` size is increased to support the ppc64le architecture. ([OCPBUGS-77551](https://redhat.atlassian.net/browse/OCPBUGS-77551))

- Before this update, faulty `vCenter` matching logic caused boot image update failures in multi center vSphere clusters. As a consequence, the Machine Config Operator (MCO) degraded when boot image updates were enabled for this scenario. With this update, the matching `vCenter` logic is fixed. As a result, boot image updates work as expected in 4.21 for multi center vSphere clusters. ([OCPBUGS-77577](https://redhat.atlassian.net/browse/OCPBUGS-77577))

- Before this update, `NetworkPolicy` egress rules hard-coded port 6443 for Kube API Server access. Because hosted control planes allows custom API server ports through the `hostedcluster.spec.networking.apiServer.port` parameter, Operator Lifecycle Manager (OLM) Operators failed to communicate with the Kube API Server in the hosted clusters, which used non-default API ports. As a consequence, the Operator functionality and catalog operations were broken. With this release, the hard-coded port 6443 is replaced with wildcard egress (**egress: \[{}\]**) for the Kube API Server traffic. Explicit DNS rules (ports 53, 5353) are also added for documentation and future policy refinements. As a result, OLM supports hosted control planes deployments with any configured API server port. ([OCPBUGS-77580](https://redhat.atlassian.net/browse/OCPBUGS-77580))

- Before this update, `NetworkPolicy` egress rules in Operator Lifecycle Manager (OLM) Classic hard-coded port 6443 for Kube API Server access across static manifests and generated policies. Because hosted control planes allows custom API server ports that differ from 6443, OLM (Classic) components (`olm-operator`, `catalog-operator`, and `packageserver`) did not communicate with the Kube API Server in hosted clusters that used custom API ports. As a consequence, this issue prevented Operator installation and catalog operations. With this release, `NetworkPolicy` egress rules are updated to use a wildcard (**egress: \[{}\]**) for Kube API Server traffic in both static manifests and dynamic policy generation code. Explicit DNS rules (ports 53, 5353) are also added for future policy refinements. As a result, OLM (Classic) supports hosted control planes deployments with any configured API server port. ([OCPBUGS-77712](https://redhat.atlassian.net/browse/OCPBUGS-77712))

- Before this update, the `olm` cluster Operator did not detect version changes during cluster upgrades. As a consequence, the Operator failed to report the `Progressing=True` status during upgrades, which prevented accurate upgrade monitoring. With this release, a new version detection logic compares the release version with the stored Operator version and sets the `Progressing=True` status when an upgrade is detected. As a result, the Operator correctly reports the Progressing status during upgrades, which improves upgrade observability. ([OCPBUGS-77826](https://redhat.atlassian.net/browse/OCPBUGS-77826))

- Before this update, when you clicked the **Add access** button on the **Project access** tab on the **Project** details page while in the **Developer** perspective, the **Save** button was disabled and a potential error occurred. With this release, the **Project access** tab works as expected. ([OCPBUGS-77882](https://redhat.atlassian.net/browse/OCPBUGS-77882))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:3881 - OpenShift Container Platform 4.17.5 fixed issues

Issued: 10 March 2026

OpenShift Container Platform release 4.17.5 is now available. The list of fixed issues that are included in the update is documented in the [RHBA-2026:3881](https://access.redhat.com/errata/RHBA-2026:3881) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:3858](https://access.redhat.com/errata/RHBA-2026:3858) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.5 --pullspecs
```

### Fixed issues

The following issues are fixed for this release:

- Before this update, multiple KubeletConfig ConfigMaps were associated with a NodePool upon update. As a consequence, NodePool update failed and multiple ConfigMaps were stuck in the `Updating` state. With this release, single ConfigMap association for NodePool updates are implemented, eliminating multiple ConfigMap errors. As a result, updating a NodePool references only a single ConfigMap, resolving the stuck `Updating` state issue and eliminating stale ConfigMaps. ([OCPBUGS-62496](https://issues.redhat.com/browse/OCPBUGS-62496))

- Before this update, the upgrade from 4.18.26 to 4.19 created an unassigned loadbalancer service, blocking the upgrade process. As a consequence, service creation blockage during upgrade caused it to fail. With this release, loadbalancer service IP assignment is fixed during upgrade. As a result, loadbalancer service no longer blocks upgrades in HCP clusters, enabling smooth upgrade process. ([OCPBUGS-75930](https://issues.redhat.com/browse/OCPBUGS-75930))

- Before this update, `oc-mirror v2` failed in containerized environments because of user ID lookup failure in the `registriesd` module. As a consequence, users experienced failure in containerized environments during the signature preparation phase due to unknown user IDs. With this release, `oc-mirror` works in containerized environments with dynamic UIDs. As a result, `oc-mirror v2` in containerized environments such as OpenShift CI, no longer fails due to the `unknown userid` error, improving its compatibility and reliability. ([OCPBUGS-77222](https://issues.redhat.com/browse/OCPBUGS-77222))

- Before this update, a regression introduced in version OpenShift Container Platform 4.15 impacted the `AlertingRule` logic, leading to inaccurate processing of alert definitions. This regression caused the system to generate duplicate alerts for the same event, causing it to misinterpret alert definitions and cluttered monitoring dashboards. With this release, the underlying regression is resolved, restoring the intended behavior and logic to the `AlertingRule` component. ([OCPBUGS-77271](https://issues.redhat.com/browse/OCPBUGS-77271))

- Before this update, the Machine Config Operator (MCO) failed to log in to vCenter during installation, which resulted in the vSphere credentials being erroneously recorded as part of the login error message. With this release, the error message is updated to exclude sensitive details, ensuring that the MCO no longer logs credentials on login failure. ([OCPBUGS-77354](https://issues.redhat.com/browse/OCPBUGS-77354))

- Before this update, frequent ignition-server pod updates led to continuous restarts due to changes in deployment and container image. As a consequence, ignition-server pods frequently restarted, causing service instability for you. With this release, the ignition-server pod does not flap and restart due to hypershift-controlplane-manager updates. As a result, ignition-server pod restarts are reduced, improving service stability. ([OCPBUGS-77365](https://issues.redhat.com/browse/OCPBUGS-77365))

- Before this update, the mutual TLS configuration on the default IngressController caused canary and console health checks to fail, degrading Ingress and Console Operators due to required client certificates. As a consequence, Ingress and console Operators degraded. With this release, the IngressController mTLS setup no longer breaks canary and console health checks. As a result, the mTLS setup no longer causes instability in the cluster, ensuring proper operation of Ingress and Console Operators. ([OCPBUGS-77432](https://issues.redhat.com/browse/OCPBUGS-77432))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:3402 - OpenShift Container Platform 4.17.4 image release, fixed issues, and security update

Issued: 03 March 2026

OpenShift Container Platform release 4.17.4 is now available. The list of bug fixes that are included in the update is documented in the [RHSA-2026:3402](https://access.redhat.com/errata/RHSA-2026:3402) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:3400](https://access.redhat.com/errata/RHBA-2026:3400) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.4 --pullspecs
```

### Fixed issues

The following issues are fixed for this release:

- Before this update, when the PTP Operator monitored the digital phase-locked loop (DPLL) offset, and the DPLL reached a steady state, the offset value could be temporarily below the threshold to be considered locked because of the high variability of the offset. As a consequence, the PTP boundary clock (T-BC) would announce its clock class before the `ptp4l` program and the DPLL reached a locked state. With this release, clock class decisions are started only after a minimum number of samples. As a result, the clock class is announced after the DPLL is stabilized. ([OCPBUGS-73795](https://issues.redhat.com/browse/OCPBUGS-73795))

- Before this update, the Baseboard Management Controller (BMC) firmware lacked a structured error response for `UserName` and `Password` parameters, which caused the BMC to reject ISO mounting during NVIDIA Deep GPU Xceleration (DGX) B200 node provisioning. As a consequence, automated provisioning failed. With this release, the firmware handling of credentials is updated, which adds handling for missing `UserName` and `Password` parameters in the Redfish `InsertMedia` response. As a result, Bare Metal Operator (BMO) and Ironic mounting failures are resolved and automated provisioning of NVIDIA DGX B200 nodes is enabled. ([OCPBUGS-74404](https://issues.redhat.com/browse/OCPBUGS-74404))

- Before this update, the user workload Prometheus Operator did not validate the `webhookURL` secret reference in the MSTeams receiver configuration of the `AlertmanagerConfig` custom resource. As a consequence, an invalid or missing `webhookURL` secret could be accepted, causing the user workload `Alertmanager` to crash at runtime. With this update, the user workload Prometheus Operator validates the `webhookURL` secret for MSTeams receivers, rejecting invalid configurations before the configurations can affect the `Alertmanager`. ([OCPBUGS-74477](https://issues.redhat.com/browse/OCPBUGS-74477))

- Before this update, a race condition which was caused by concurrent map writes on the `vpa.Conditions` parameter within the OpenShift Container Platform Vertical Pod Autoscaler (VPA) recommender led to the crashing of VPA pods and caused resource scaling instability within the OpenShift Container Platform cluster. With this release, the VPA recommender ensures thread-safe access to race conditions. As a result, the concurrent map write error in the `vpa-recommender` parameter is resolved and VPA pod crashes are prevented. ([OCPBUGS-76296](https://issues.redhat.com/browse/OCPBUGS-76296))

- Before this update, the `UnmanagedRoutes` alert incorrectly fired for a correctly managed ingress resource that owned a route, if another unmanaged ingress resource with the same name was on another namespace. This issue occurred even if the second ingress resource did not own a route resource. With this release, the controller correctly identifies those ingress resources with conflicting names. As a result, an alert only fires if an ingress owns a route, and is not managed, even when there are ingress resources with the same name. ([OCPBUGS-76641](https://issues.redhat.com/browse/OCPBUGS-76641))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:2984 - OpenShift Container Platform 4.17.3 fixed issues and security update

Issued: 24 February 2026

OpenShift Container Platform release 4.17.3 is now available. The list of bug fixes that are included in the update is documented in the [RHSA-2026:2984](https://access.redhat.com/errata/RHSA-2026:2984) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:2982](https://access.redhat.com/errata/RHBA-2026:2982) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.3 --pullspecs
```

### Known issues

This release contains the following known issue:

- When attempting a simultaneous BIOS and Baseboard Management Controller (BMC) firmware update on a Dell R740, the BMC update might fail, leaving the server powered down and unresponsive. This issue occurs when the update process does not complete successfully, causing the system to remain in a non-operational state. ([OCPBUGS-62009](https://issues.redhat.com/browse/OCPBUGS-62009))

### Fixed issues

The following issues are fixed for this release:

- Before this update, the Machine API Provider OpenStack (MAPO) created an event for every single reconcile, even when no significant state changes such as a create, update, or delete had occurred. This event generation led to cluttered event logs, strained system performance, and frequently disrupted monitoring and alerting systems. With this release, the reconcile function is modified to capture the original `ResourceVersion` and only emit an event when the machine `ResourceVersion` changes. Additionally, the event name was changed from `Reconciled` to `Updated` to better align with other machine API providers. ([OCPBUGS-69644](https://issues.redhat.com/browse/OCPBUGS-69644))

- Before this update, when a `HostedCluster` using external Domain Name Service (DNS) domains was updated to remove an `allowedCIDRBlocks` configuration, the external router `LoadBalancer` service was not updated to reflect this change. This resulted in external clients being able to access the `kube-apiserver` service from any IP address, bypassing the configured Classless Inter-Domain Routing (CIDR) restrictions. With this release, the `LoadBalancerSourceRanges` configuration is not removed from the external `kube-apiserver` service when the `allowedCIDRBlocks` configuration is removed from the `HostedCluster` resource, ensuring consistent security across both internal and external traffic. ([OCPBUGS-71133](https://issues.redhat.com/browse/OCPBUGS-71133))

- Before this update, catalogs rebuilt by the `oc-mirror` plugin were only in Open Container Initiative (OCI) format, which created compatibility issues because certain container registries did not accept this specific format. This often resulted in failed image uploads or registry errors during the mirroring process. With this release, the code is updated to allow for the conversion of the catalog format to one that is accepted by the target container registry. As a result, the conversion of catalog images generated by the `oc-mirror` plugin no longer fail. ([OCPBUGS-74981](https://issues.redhat.com/browse/OCPBUGS-74981))

- Before this update, the system failed to correctly parse registry configuration files when the `use-sigstore-attachments parameter` was explicitly set to `false`. These files were misinterpreted as uninitialized. This meant that the `oc-mirror` plugin would ignore the existing user-defined setup and generate a new configuration file. With this release, the code is fixed to recognize an explicit `false` value as a valid user configuration. As a result, the `oc-mirror` plugin now properly adheres to the existing user-defined settings, preventing unnecessary file overwrites and ensuring that signature attachment preferences are preserved. ([OCPBUGS-76126](https://issues.redhat.com/browse/OCPBUGS-76126))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHBA-2026:2637 - OpenShift Container Platform 4.17.2 fixed issues

Issued: 17 February 2026

OpenShift Container Platform release 4.17.2 is now available. The list of bug fixes that are included in the update is documented in the [RHBA-2026:2637](https://access.redhat.com/errata/RHBA-2026:2637) advisory. The RPM packages that are included in the update are provided by the [RHBA-2026:2630](https://access.redhat.com/errata/RHBA-2026:2630) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.2 --pullspecs
```

### Enhancements

This release contains the following enhancements:

- With this update, the application addresses a denial of service vulnerability in the Logrus library, specifically when handling large single-line payloads without newline characters. The new feature ensures that the Logrus library, when used in our application, does not fail to process large input data because of the `token too long` error. By implementing this fix, applications using Logrus do not experience unavailability due to this issue. This improvement is available in Logrus versions 1.8.3, 1.9.1, and 1.9.3 and later. ([OCPBUGS-74282](https://issues.redhat.com/browse/OCPBUGS-74282))

### Fixed issues

The following issues are fixed for this release:

- Before this update, the `cluster-node-tuning-operator` object used a hard-coded client certificate authority source that failed on HyperShift. As a consequence, the `cluster-node-tuning-operator` pod failed to listen on the 60000 port. With this release, the `cluster-node-tuning-operator` object listens on the 60000 port and the inactive target is resolved. ([OCPBUGS-55399](https://issues.redhat.com/browse/OCPBUGS-55399))

- Before this update, `kubevirt` object virtual machine (VM) eviction strategy was not set to `external` during a node drain process. With this release, the eviction strategy for `kubevirt` VMs is customizable. As a result, `kubevirt` VMs in hosted control planes correctly use the specified eviction strategy, ensuring smooth node draining during infrastructure cluster upgrades. ([OCPBUGS-58397](https://issues.redhat.com/browse/OCPBUGS-58397))

- Before this update, the agent did not compare the physical and usable RAM sizes correctly on certain virtual machines (VM), causing discrepancies. With this release, the incorrect RAM size calculation on certain VMs is fixed and uses a consistent method for all cases. As a result, the RAM calculation accuracy is improved, ensuring correct host memory reporting for users. ([OCPBUGS-66374](https://issues.redhat.com/browse/OCPBUGS-66374))

- Before this update, users attempted to access unauthorized API resources on vSphere clusters, and caused a `500` error when accessing metrics. With this release, the 8445 port issue on vSphere is fixed and returns a `401 forbidden` response, improving metrics access in vSphere environments. ([OCPBUGS-74569](https://issues.redhat.com/browse/OCPBUGS-74569))

- Before this update, autoscaling imbalance occurred because of ignored labels not added to worker nodes. As a consequence, nodes in 3 pools scaled unevenly, and caused workload imbalance. With this release, the autoscaler ignores certain labels for even distribution in node pools. As a result, nodes in 3 pools scale up more evenly, improving the distribution of the workload. ([OCPBUGS-74893](https://issues.redhat.com/browse/OCPBUGS-74893))

- Before this update, the **Subscription** details list page was empty because of a missing code fix in the release team build cycle. With this release, the **Subscription** details list page is populated, improving user navigation. ([OCPBUGS-74998](https://issues.redhat.com/browse/OCPBUGS-74998))

- Before this update, the `collect-profiles` job was affected by maintenance difficulties, causing confusion for customers and support engineers during troubleshooting. With this release, the `collect-profiles` job is removed, improving user experience and reducing maintenance effort. ([OCPBUGS-76266](https://issues.redhat.com/browse/OCPBUGS-76266))

- Before this update, the upgrade to OpenShift Container Platform 4.21.0 enforced short name mode, and caused image pull failures with multiple sources. As a consequence, end users experienced image pull failure due to enforced short name mode. With this release, short name mode is disabled in OpenShift Container Platform 4.21.0-0.nightly-2026-02-10-112229 and resolves the image pull failure issue. As a result, short name mode is disabled, preventing CRI-O failures when pulling images with an unqualified search. ([OCPBUGS-76356](https://issues.redhat.com/browse/OCPBUGS-76356))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).

## RHSA-2026:2129 - OpenShift Container Platform 4.17.1 fixed issues and security update

Issued: 10 February 2026

OpenShift Container Platform release 4.17.1 is now available. The list of bug fixes that are included in the update is documented in the [RHSA-2026:2129](https://access.redhat.com/errata/RHSA-2026:2129) advisory. The RPM packages that are included in the update are provided by the [RHSA-2026:2082](https://access.redhat.com/errata/RHSA-2026:2082) advisory.

Space precluded documenting all of the container images for this release in the advisory.

You can view the container images in this release by running the following command:

``` terminal
$ oc adm release info 4.21.1 --pullspecs
```

### Enhancements

This release contains the following enhancements:

- With this update, dual-stack networking support is added for deploying a hosted control plane on OpenShift Container Platform Virtualization with `Kubevirt`. The Cluster Network Operator (CNO) now recognizes `Kubevirt` as a supported platform for dual-stack, which enables the successful deployment of hosted control plane with IPv4/IPv6 dual-stack networking. This enhancement ensures a smoother deployment process for dual-stack networking configurations. ([OCPBUGS-69941](https://issues.redhat.com/browse/OCPBUGS-69941))

- With this update, the API request limits in the `csi-snapshot-controller` are increased, which addresses low limits that caused throttling during snapshot processing. This enhancement ensures smoother and more efficient handling of snapshot operations, which improves the scalability and performance of the `csi-snapshot-controller`. ([OCPBUGS-72391](https://issues.redhat.com/browse/OCPBUGS-72391))

### Known issues

This release contains the following known issues:

- If you try to use the OpenShift Container Platform web console to create a `Kueue` custom resource (CR) by using the form view, the web console shows an error and the resource cannot be created. As a workaround, use the YAML view to create a `Kueue` CR instead. ([OCPBUGS-58118](https://issues.redhat.com/browse/OCPBUGS-58118))

- When you select **Ecosystem** → **Software Catalog** in the unified software catalog view of the web console, you must enter an existing project name or create a new project to view the software catalog. The project selection field does not affect how catalog content is installed on the cluster. As a workaround, enter any existing project name to view the software catalog. ([OCPBUGS-61870](https://issues.redhat.com/browse/OCPBUGS-61870))

- Starting with OpenShift Container Platform 4.21, there is a decrease in the default maximum open files soft limit for containers. As a consequence, you might experience application failures. To work around this problem, workloads can set their ulimit inside of the container up to the new defaulted hard limit of 524288. ([OCPBUGS-62327](https://issues.redhat.com/browse/OCPBUGS-62327))

- Before this update, event logs for the Global Network Resource-Device (GNR-D) interfaces were ambiguous due to identical three-letter prefixes ("eno"). As a consequence, affected interfaces were not clearly identified during state changes. With this release, the interfaces used by the `ptp-operator` are changed to follow the "path" naming convention, which ensures that per clock events are identified correctly based on interface names and clearly indicate which clock is affected by state changes. ([OCPBUGS-62817](https://issues.redhat.com/browse/OCPBUGS-62817))

- Using a Telecom Time Synchronous Clock (T-TSC) configuration causes the ts2phc metrics to report "unlocked" instead of "locked". As a result, you might encounter inaccurate Precision Time Protocol (PTP) clock state reporting. To work around this issue, remove the `ts2phc` metric. ([OCPBUGS-63158](https://issues.redhat.com/browse/OCPBUGS-63158))

- The PTP Daemon failed to lock after reboot due to an initial offset convergence issue, which caused long reboot times for the PTP Daemon and the clock to never lock. This issue is planned to be fixed in a later release. ([OCPBUGS-66252](https://issues.redhat.com/browse/OCPBUGS-66252))

### Fixed issues

The following issues are fixed for this release:

- Before this update, the HyperShift CLI instantiated Microsoft Azure SDK clients without passing cloud configuration options, which caused all clients to default to Azure Public Cloud. As a consequence, hosted clusters that were created or managed in Azure Government Cloud or Azure China Cloud failed because the Azure SDK clients could not connect to the correct cloud endpoints. With this release, a `GetAzureCloudConfiguration()` helper function is added to convert cloud names to Azure SDK cloud configurations. All Azure SDK client instantiations are also updated across 15 locations in the HyperShift CLI and `control-plane-operator` to use proper cloud configuration from `HostedCluster.Spec.Platform.Azure.Cloud` (for cluster commands and `control-plane-operator`). As a result, the HyperShift CLI and `control-plane-operator` correctly support creating and managing hosted clusters in Azure Government Cloud and Azure China Cloud in addition to Azure Public Cloud. ([OCPBUGS-33372](https://issues.redhat.com/browse/OCPBUGS-33372))

- Before this update, alerts in the project overview were not visible because the application was querying an incorrect API. With this release, the application now queries the correct API and displays the project alerts. ([OCPBUGS-33879](https://issues.redhat.com/browse/OCPBUGS-33879))

- Before this update, the bootstrap logs could not be collected as the SSH connection was dropped because a security-group rule for the bootstrap machine was missing. With this release, an additional security-group is added to the bootstrap machine to enable SSH connection and to enable log collection. ([OCPBUGS-34950](https://issues.redhat.com/browse/OCPBUGS-34950))

- Before this update, the `hostedcontrolplane` controller crashed when the `hcp.Spec.Platform.AWS.CloudProviderConfig.Subnet.ID` parameter was undefined because the code accessed the `config.Subnet.ID` parameter without first checking if the `config.Subnet` value was nil. As a consequence, the control plane\`HostedControlPlane\` resourceer before accessing the `Subnet.ID` parameter and the check uses `ptr.Deref(config.Subnet.ID, "")` for safe dereferencing. As a result, the control plane Operator no longer crashes when the `CloudProviderConfig.Subnet` parameter is not specified. Instead, the control plane Operator uses an empty string for the `subnet ID` parameter to gracefully handle the missing field. ([OCPBUGS-38358](https://issues.redhat.com/browse/OCPBUGS-38358))

- Before this update, the controller created and deleted a file with a random name when it was setting up authentication to Amazon Web Services (AWS). As a consequence, the controller continuously allocated more memory. With this release, the same file name is used instead of a random file name. As a result, the kernel re-uses the `dentry` instead of requesting a new one for each file. ([OCPBUGS-38759](https://issues.redhat.com/browse/OCPBUGS-38759))

- Before this update, if the `ovnkube-controller` on a node failed to process updates and configure its local OVN database, the OVN-controller could connect to this stale database. This caused the OVN-controller to consume outdated EgressIP configurations and send incorrect Gratuitous ARPs (GARPs) for an IP address that might have already moved to a different node. With this release, the OVN-Controller is blocked from sending these GARPs during the time when the `ovnkube-controller` is not processing updates. As a result, network disruptions are prevented by ensuring GARPs are not sent based on stale database information. ([OCPBUGS-42303](https://issues.redhat.com/browse/OCPBUGS-42303))

- Before this update, the CA certificate reference to `HelmChartRepository` caused chart installation failure. As a consequence, Helm chart installation failed because it could not find the chart. With this release, the issue is fixed. As a result, the CA certificate configuration no longer breaks the Helm chart installation. ([OCPBUGS-44235](https://issues.redhat.com/browse/OCPBUGS-44235))

- Before this update, if NetworkManager was restarted or crashed on a node with a `br-ex` interface managed by NMState, the node lost network connectivity. With this release, a fallback check in the dispatcher script was added to detect NMState-managed `br-ex` interfaces by checking for the `br-ex-br` bridge ID when the standard `br-ex` bridge ID is not found. As a result, nodes with this interface type do not lose network connectivity when NetworkManager restarts or crashes. ([OCPBUGS-54682](https://issues.redhat.com/browse/OCPBUGS-54682))

- Before this update, unintended executable permissions were set on generated files during mirror operation which caused potential unexpected behavior in user workflows. With this release, the unintended executable permissions are removed from generated files during the `oc-mirror` v2 operation. As a result, the stability of the `oc-mirror` tool is improved. ([OCPBUGS-55489](https://issues.redhat.com/browse/OCPBUGS-55489))

- Before this update, the **operand details** page would incorrectly show information using only half of the screen’s viewport. With this release, the operand details take up the full page width as expected. ([OCPBUGS-55746](https://issues.redhat.com/browse/OCPBUGS-55746))

- Before this update, concurrent map iteration and write in the `kube-apiserver` caused crashes on audit log events. As a consequence, when an API server crashed, the other API servers were stormed with kubelet LIST/WATCH requests that caused disruptions. With this release, the concurrent map iteration and write error is resolved. As a result, API disruptions are prevented. ([OCPBUGS-56594](https://issues.redhat.com/browse/OCPBUGS-56594))

- Before this update, setting an invalid certificate secret name in the service annotation `service.beta.openshift.io/serving-cert-secret-name` parameter caused the service certificate authority (CA) Operator to hotloop. With this release, the Operator stops retrying to create the secret after 10 tries. The number of retries cannot be changed. ([OCPBUGS-56599](https://issues.redhat.com/browse/OCPBUGS-56599))

- Before this update, the Microsoft Azure machine provider was not passing the `dataDisks` configuration from the machine set into the virtual machine creation API request for the Azure Stack Hub. As a consequence, new machines were created without the specified data disks because the configuration was silently ignored during the VM creation process. With this release, the VM creation for the Azure Stack Hub is updated to include the `dataDisks` configuration. An additional update manually implements the behavior of the `deletionPolicy: Delete` parameter in the controller because the Azure Stack Hub does not natively support this option. As a result, data disks are correctly provisioned on the Azure Stack Hub VMs. The `Delete` policy is also functionally supported, which ensures that disks are properly removed when their machines are removed. ([OCPBUGS-56664](https://issues.redhat.com/browse/OCPBUGS-56664))

- Before this update, the `oc adm` `must-gather` volume checker script assumed that the directory was empty. As a consequence, if the directory was initially not empty, the node disk size was incorrectly calculated. With this release, the size of directory is always correctly calculated. ([OCPBUGS-56691](https://issues.redhat.com/browse/OCPBUGS-56691))

- Before this update, when the `LookupDefaultOCPVersion` function was called without a specified release stream, the system might have tried to use a multi-architecture OpenShift Container Platform version that was newer than what the currently installed HyperShift Operator supported. As a consequence, potential compatibility issues occurred. With this release, the logic for determining the default OpenShift Container Platform version is updated so that it consults the supported-versions config map to identify the latest stable multi-architecture OpenShift Container Platform release image that is compatible with the HyperShift Operator. As a result, when no release stream is provided, the system defaults to an OpenShift Container Platform version that is guaranteed to be supported by the installed HyperShift Operator, which prevents compatibility problems. ([OCPBUGS-56701](https://issues.redhat.com/browse/OCPBUGS-56701))

- Before this update, any unrelated changes to a `netpol` resource triggered a full reconcile of the object, including deleting and re-adding rules. With this release, a `netpol` object fully reconciles when required. Otherwise, the object reconciliation is skipped. ([OCPBUGS-56749](https://issues.redhat.com/browse/OCPBUGS-56749))

- Before this update, the installation did not fail if you annotated the `AgentClusterInstall` manifest with incorrect edits to the `install-config.yaml` file overrides. Instead, the installation continued to proceed by using incomplete data from the `AgentClusterInstall` manifest excluding the `install-config.yaml` file overrides. As a consequence, any error in the install-config overrides meant that all configurations passed in the `install-config.yaml` file overrides were ignored, including the Federal Information Processing Standard (FIPS) mode setting. With this release, the cluster installation proceeds only when the data is valid for both the manifest and its annotations. As a result, cluster installation does not proceed unless all of the `install-config` overrides are applied successfully. ([OCPBUGS-56913](https://issues.redhat.com/browse/OCPBUGS-56913))

- Before this update, some error messages in the **login** page of the web console were not localized. As a consequence, those messages were always displayed in English. With this release, these error messages now adapt to your preferred language. ([OCPBUGS-56915](https://issues.redhat.com/browse/OCPBUGS-56915))

- With this release, when service endpoints are deleted or updated, the cleanup process correctly uses the service port to match and remove stale `conntrack` entries. This change ensures that network connectivity continues to work reliably across endpoint lifecycle events. ([OCPBUGS-57053](https://issues.redhat.com/browse/OCPBUGS-57053))

- Before this update, when clusters that used multi-architecture release payload images with the `ClusterVersion` object `spec.desiredUpdate.architecture` field set to `Multi`, the Cluster Version Operator (CVO) was not populated with update recommendations for later releases. With this release, a comparison of incorrect values is fixed. As a result, the update recommendations are populated. ([OCPBUGS-57646](https://issues.redhat.com/browse/OCPBUGS-57646))

- Before this update, a pod with a secondary interface in an OVN-Kubernetes `localnet` network (mapped to the `br-ex` bridge) could communicate with pods on the same node that used the default network for connectivity only if the `localnet` IP addresses were within the same subnet as the host network. With this release, the `localnet` IP addresses can be drawn from any subnet. In this generalized case, an external router outside the cluster is expected to connect the `localnet` subnet to the host network. ([OCPBUGS-59657](https://issues.redhat.com/browse/OCPBUGS-59657))

- Before this update, a problem with signal handling in the `keepalived` container caused an unnecessary delay in failover when the nodes were restarted. As a consequence, access to the API and ingress services was disrupted. With this release, the signal handling is fixed so failover occurs immediately. As a result, disruption to the API and ingress services is minimized. ([OCPBUGS-59925](https://issues.redhat.com/browse/OCPBUGS-59925))

- Before this update, the `must-gather` script failed because of an improper `pkill` command syntax with multiple patterns. As a consequence, the script continued to run despite disk space issues and a `pkill` failure. With this release, the `must-gather` script correctly handles `pkill` with multiple patterns. As a result, the script stops running when disk space is insufficient, which improves system stability. ([OCPBUGS-59951](https://issues.redhat.com/browse/OCPBUGS-59951))

- Before this update, any custom label and annotation added to the `openshift-nmstate` namespace was incorrectly removed. With this release, a fix is appied to OpenShift Container Platform so that any custom label and annotation added to the `openshift-nmstate` namespace is not removed in error. ([OCPBUGS-60083](https://issues.redhat.com/browse/OCPBUGS-60083))

- Before this update, gRPC connection logs were set at a highly verbose log level. This generated an excessive number of messages, which caused the logs to overflow. With this release, the gRPC connection logs have been moved to the V(4) log level. Consequently, the logs no longer overflow, because these specific messages are now less verbose by default. ([OCPBUGS-60108](https://issues.redhat.com/browse/OCPBUGS-60108))

- Before this update, cluster namespaces with the "nodes" suffix in their name would cause the Performance Profile Creator (PPC) to fail when mistaking incorrect `namespace` directories with the `must-gather` `nodes` directories in the `must-gather` processed by the PPC. With this release, the PPC now correctly excludes the `namespaces` directory when processing the must-gather data to create a suggested `PerformanceProfile` value. ([OCPBUGS-60218](https://issues.redhat.com/browse/OCPBUGS-60218))

- Before this update, during failover, the system’s duplicate address detection (DAD) could incorrectly disable the Egress IPv6 address if it was briefly present on both nodes, breaking the connection. With this release, the Egress IPv6 is configured to skip the DAD check during failover, guaranteeing uninterrupted egress IPv6 traffic after an Egress IP address successfully moves to a different node and ensuring greater network stability. ([OCPBUGS-60468](https://issues.redhat.com/browse/OCPBUGS-60468))

- Before this update, an external actor could uncordon a node that the Machine Config Operator (MCO) is draining. As a consequence, the MCO and the scheduler would schedule and unschedule pods at the same time, which prolonged the drain process. With this release, the MCO attempts to recordon the node if an external actor uncordons it during the drain process. As a result, the MCO and scheduler no longer schedule and remove pods at the same time. ([OCPBUGS-60537](https://issues.redhat.com/browse/OCPBUGS-60537))

- Before this update, the bare-metal installer-provisioned infrastructure deployment accepted non-integer `mtu` values in the `install-config.yaml` file. As a consequence, invalid `mtu` values in the yaml file caused runtime errors. With this release, the installation program validates `mtu` as an integer in the `install-config.yaml` file. As a result, runtime errors are prevented. ([OCPBUGS-60752](https://issues.redhat.com/browse/OCPBUGS-60752))

- Before this update, when a `MachineDeployment` object was in the process of upgrading its machines and the Cluster Autoscaler was also scaling the `MachineDeployment` object, the Cluster Autoscaler could remove new machines by scaling down the `MachineDeployment` object for under-utilized nodes. With this release, scale down does not occur when a `MachineDeployment` object is in the process of upgrading its machines. ([OCPBUGS-60790](https://issues.redhat.com/browse/OCPBUGS-60790))

- Before this update, the `MachineHealthCheck` custom resource definition (CRD) did not document the default value for the `maxUnhealthy` field. With this release, the CRD documents the default value. ([OCPBUGS-60901](https://issues.redhat.com/browse/OCPBUGS-60901))

- Before this update, a bug prevented the `ValidatingAdmissionPolicy` resource from applying to certain OpenShift Container Platform API resources, such as the `BuildConfig` and `DeploymentConfig` resources. As a consequence, custom admission policies were not enforced on these specific resources, which potentially allowed configurations that did not meet organizational standards to be created or updated. With this release, the validation logic is corrected to ensure that the `ValidatingAdmissionPolicy` resource now correctly identifies and applies to all intended OpenShift Container Platform resources. As a result, users can consistently enforce policies across their entire cluster, including the `BuildConfig` and `DeploymentConfig` resources. ([OCPBUGS-61056](https://issues.redhat.com/browse/OCPBUGS-61056))

- Before this update, the YAML editor in the web console would default to indenting YAML files with four spaces. With this release, the default indentation has changed to two spaces to align with recommendations. ([OCPBUGS-61393](https://issues.redhat.com/browse/OCPBUGS-61393))

- Before this update, the Cluster Ingress Operator pod restarted with existing `IngressController` resources in `Available` or `Degraded` status, which caused the `ingress_controller_conditions` metric to disappear from the Operator’s `/metrics` endpoint. As a consequence, you could not monitor the `IngressController` status following a pod restart. With this release, the `IngressControllerConditions` metric is set during every reconciliation cycle, regardless of whether an Ingress controller status update occurred, which ensures reliable and continuous monitoring of the `IngressController` health. ([OCPBUGS-61508](https://issues.redhat.com/browse/OCPBUGS-61508))

- Before this update, the **Operand details** page in the web console would show additional status items in a third column, which resulted in the content appearing squashed. With this update, only two columns display in the **Operand details** page. ([OCPBUGS-61519](https://issues.redhat.com/browse/OCPBUGS-61519))

- Before this update, when you resized the persistent volume claim (PVC) close to creation time, the PV bound to PVC would sometimes not be found. With this release, the PV bound to PVC is found when you resize the PVC close to creation time. ([OCPBUGS-61547](https://issues.redhat.com/browse/OCPBUGS-61547))

- Before this update, an `NMState` service failure occurred in OpenShift Container Platform deployments because of a `NetworkManager-wait-online` dependency issue in bare metal and multiple network interface controller (NIC) environments. As a consequence, an incorrect network configuration caused deployment failures. With this release, the `NetworkManager-wait-online` dependency for bare metal deployments is updated, which reduces deployment failures and ensures `NMState` service stability. ([OCPBUGS-61695](https://issues.redhat.com/browse/OCPBUGS-61695))

- Before this update, deploying hosted control planes on OpenShift Container Platform 4.20 and later with user-supplied `ignition-server-serving-cert` and `ignition-server-ca-cert secrets` parameters, along with the `disable-pki-reconciliation annotation` parameter, caused the system to remove the user supplied ignition secrets and the `ignition-server` pods to fail. With this release, the `Ignition-server` secrets are preserved during reconciliation after removing the delete action for the `disable-pki-reconciliation` annotation, which ensures that `ignition-server` pods start up completely. ([OCPBUGS-61776](https://issues.redhat.com/browse/OCPBUGS-61776))

- Before this update, OpenShift Container Platform 4.16 and later versions failed to respect the timeout `http-keep-alive` setting due to a known upstream HAProxy bug, preventing users from effectively managing connection persistence. This lack of control resulted in inconsistent connection behaviors, where long-lived sessions might be terminated unexpectedly or held open longer than normal. With this release, the `HTTPKeepAliveTimeout` tuning option is integrated into the `IngressController` API, providing a formal way for customers to configure and enforce this specific timeout. As a result, cluster administrators have the granular control necessary to align connection persistence with specific application needs. ([OCPBUGS-61858](https://issues.redhat.com/browse/OCPBUGS-61858))

- Before this update, when a HyperShift `HostedCluster` used external Domain Name Service (DNS) domains and endpoint access with PublicAndPrivate, the `allowedCIDRBlocks` parameters were incorrectly applied only to the internal `kube-apiserve`, which left the control plane Operator in an error state. With this release, the control plane Operator functions correctly and the `LoadBalancerSourceRanges` configuration is added to the external router `LoadBalancer` service. As a result, the external `kube-apiserver` access is properly restricted to the specified `allowedCIDRBlocks` parameter. ([OCPBUGS-61941](https://issues.redhat.com/browse/OCPBUGS-61941))

- Before this update, after disabling the local Alertmanager, Prometheus retained Alertmanager configuration references, which caused failed Domain Name Service (DNS) queries and false alerts. With this release, the Cluster Monitoring Operator removes Alertmanager endpoints from Prometheus when Alertmanager is disabled. As result, false alerts and failed DNS queries are prevented. ([OCPBUGS-62160](https://issues.redhat.com/browse/OCPBUGS-62160))

- Before this update, two identical copies of the same controller were updating the same Certificate Authority (CA) bundle in a ConfigMap causing them to receive different metadata inputs, rewrite each other’s changes, and create duplicate events. With this release, the controllers use optimistic updating and server-side apply to avoid update events and handle update conflicts. As a result, metadata updates do not trigger duplicate events, and the expected metadata is set correctly. ([OCPBUGS-62255](https://issues.redhat.com/browse/OCPBUGS-62255))

- Before this update, the `AdminNetworkPolicy`, `AdminPolicyBasedRouteListers`, `EgressFirewall`, `EgressQoS` and `NetworkQoS` objects kept the `managedFields` status entries for nodes that had been deleted. As a consequence, a buildup of stale data occurred in etcd for large clusters with frequent node churn. With this release, the cleanup logic is fixed for all of these resource types. As a result, stale data buildup does not occur. ([OCPBUGS-62262](https://issues.redhat.com/browse/OCPBUGS-62262))

- Before this update, when you directly navigated to a page created by a web console dynamic plugin, the web console might have redirected you to a different URL. With this release, the URL redirect is removed. ([OCPBUGS-62296](https://issues.redhat.com/browse/OCPBUGS-62296))

- Before this update, Node log length was not limited. In the case of an extremely large log, this unlimited length could cause the log to not display or the browser to crash. With this release, the limits of a node log length is updated to 1000 lines so the log displays correctly. ([OCPBUGS-62483](https://issues.redhat.com/browse/OCPBUGS-62483))

- Before this update, certain InfiniBand hardware configurations could trigger invalid responses that disrupted the metrics collection process, As a consequence, no Infiniband metrics were generated. With this release, node-exporter properly handles these hardware-level reporting errors, which ensures continuous monitoring and data availability. ([OCPBUGS-62727](https://issues.redhat.com/browse/OCPBUGS-62727))

- Before this update, changes in Red Hat Enterprise Linux CoreOS (RHCOS) image layering increased space usage on the rendezvous node ephemeral temporary file system to approximately 9.4GB during cluster bootstrapping. As a consequence, because the ephemeral temporary file system was capped at 50% of available RAM, installation would fail on hosts with less than 19GiB of memory due to insufficient space for container images. With this release, the additional data is moved to a separate temporary file system. As a result, any rendezvous host meeting the minimum RAM requirement for a control plane node (16GB) has sufficient capacity to successfully bootstrap a cluster. ([OCPBUGS-62790](https://issues.redhat.com/browse/OCPBUGS-62790))

- Before this update, a bug in the construction of the `oc adm inspect --all-namespaces` command prevented the `must-gather` utility from correctly identifying and capturing specific resource types. As a consequence, there was incomplete diagnostic data because information regarding the `leases` and `csistoragecapacities` resources, and the `assisted-installer` namespace, was missing from generated bundles. With this release, the command construction logic is corrected to ensure that these resources are properly targeted during the inspection process. As a result, the `must-gather` utility provides a comprehensive set of logs and metadata for these components, which enables more effective troubleshooting of storage and installation issues. ([OCPBUGS-63189](https://issues.redhat.com/browse/OCPBUGS-63189))

- Before this update, the **Observe → Metric** page used the cluster-wide metrics API even when you did not have cluster-wide metrics API permissions. As a consequence, the query input showed an error and the autofill for the query input did not work without cluster-wide metrics API access. With this release, the `namespace-tenancy` metrics API is used if you do not have cluster-wide metrics API permissions, As a result, an error does not occur and autofill is available for the metrics within the selected namespace. ([OCPBUGS-63429](https://issues.redhat.com/browse/OCPBUGS-63429))

- Before this update, some **Actions** drop-down menus in the OpenShift Container Platform console contained only one menu item, which required you to open a menu for a single task. With this release, the single-item drop-down menus have been simplified to buttons. ([OCPBUGS-63471](https://issues.redhat.com/browse/OCPBUGS-63471))

- Before this update, during rolling cluster updates from etcd 3.5.19 to a release of 3.6, the wrong membership data could be propagated to new members. As a consequence, cluster updates failed with an error about too many learner members in the cluster. With this release, etcd is updated to 3.5.24, which includes fixes so that the membership-related errors do not occur. ([OCPBUGS-63473](https://issues.redhat.com/browse/OCPBUGS-63473))

- Before this update, the `oc-mirror` tool generated `ImageDigestMirrorSet` (IDMS) files that included an unnecessary, empty `status:` line at the end of the configuration. As a consequence, automated deployment failures and API validation errors occurred because the empty field was often flagged as an invalid schema or an incomplete resource during the synchronization process. With this release, the file generation logic is corrected to completely strip the empty status line from all generated IDMS files. As a result, automated workflows are streamlined by ensuring that mirrored files are immediately compatible with Kubernetes-native tools. This compatability enables more reliable GitOps integrations and reduces manual intervention during large-scale deployments. ([OCPBUGS-63480](https://issues.redhat.com/browse/OCPBUGS-63480))

- Before this update, the `ccoctl` utility would always generate a new `keypair` when the private key was not found in the output directory. Several documented procedures instruct the user to extract only the public key from an existing cluster before using the `ccoctl` utility in order to reduce the risk of the private key being compromised. As a result, users following these processes were experiencing service outages due to the newly generated keypair not matching the cluster itself. With this release, a new `keypair` is never generated when a public key is specified with the `--public-key-file` parameter. It also ensures this parameter exists on all of the `create-all` functions in order to extend this functionality. As a result, specifying the `--public-key-file` ensures the specified public key is used and the cluster continues to function as expected. ([OCPBUGS-63541](https://issues.redhat.com/browse/OCPBUGS-63541))

- Before this update, the `ccoctl` utility did not support pagination when retrieving `CloudFront` distributions. As a result, if the distribution to be deleted was not included in the first batch of results, the `CloudFront` distribution and its associated origin access identity could not be deleted successfully during the `ccoctl` Amazon Web Services (AWS) delete operation. With this release, poagination support is added to the `ccoctl` utility when fetching `CloudFront` distributions. As a result, the distribution can be located and deleted properly. ([OCPBUGS-63561](https://issues.redhat.com/browse/OCPBUGS-63561))

- Before this update, newer vSphere clusters using the YAML-based cloud configuration format were failing to honor the minimum read-only permissions provided for `ResourcePools`. As a consequence, clusters ignored specified permission constraints, which might have led to deployment errors or security policy violations when interacting with vSphere resources. With this release, the cloud configuration logic is corrected to ensure that YAML-based configurations strictly enforce the required read-only permissions for `ResourcePools`. As a result, cluster operations correctly respect the provided vSphere permission set, which ensures stable and secure resource management within restricted environments. ([OCPBUGS-63598](https://issues.redhat.com/browse/OCPBUGS-63598))

- Before this update, the CLI’s `GenerateNodePools()` function incorrectly set `AzureMarketplace` to nil when you specified the `--image-generation` flag without additional marketplace flags, which discarded your preference. Also, the `nodepool` controller failed to set the `ImageGeneration` flag when creating images from the release payload, which caused them to default to Gen2. As a consequence, when users attempted to create Microsoft Azure hosted clusters using `--image-generation` Gen1, the `NodePools` parameters were incorrectly provisioned with Gen2 images, which ignored the explicit configuration. With this release, the CLI is modified to preserve your preference by creating a proper `AzureMarketplaceImage` structure, and the `nodepool` controller explicitly sets the generation field based on the release payload (mapping Gen1 for HyperVGen1 and Gen2 for HyperVGen2). As a result, the `--image-generation` flag is now fully respected, which allows you to successfully deploy `NodePools` with their chosen image generation without being overwritten by system defaults. ([OCPBUGS-63613](https://issues.redhat.com/browse/OCPBUGS-63613))

- Before this update, the Microsoft Azure Machine API provider incorrectly attempted to use a default `platformUpdateDomainCount` parameter value of `5`, even in specific regions, such as CentralUSEUAP, that are restricted to a single fault domain. As a consequence, machine creation failed for all node types in these affected regions because Azure supports only one update domain when the fault domain count is set to `1`. With this release, the logic is updated to explicitly set the `platformUpdateDomainCount` value to `1` whenever a single fault domain is detected. As a result, Availability Sets are created with valid parameter combinations, which allows nodes to successfully provision in Azure regions that use a single fault domain. ([OCPBUGS-63729](https://issues.redhat.com/browse/OCPBUGS-63729))

- Before this update, Operator deployment templates with the `hostUsers: false` flag were not processed by the Cluster Version Operator (CVO), causing their omission in the resulting deployment. As a consequence, user deployments with `hostUsers: false` flag were missing this field, which caused incomplete deployments. With this release, support for the `hostUsers` flag in resource merge is added, which resolves the missing `hostUsers` issue in deployments. As a result, Operator deployment templates with the `hostUsers: false` flag are correctly picked up by CVO, which ensures complete deployments. ([OCPBUGS-64732](https://issues.redhat.com/browse/OCPBUGS-64732))

- Before this update, a race condition in Redfish Power interface occurred during simultaneous power operations, which caused power operations to fail. As a consequence, you could not manage power settings reliably. With this release, the race condition in Redfish Power interface is resolved, which ensures reliable power operations. ([OCPBUGS-64845](https://issues.redhat.com/browse/OCPBUGS-64845))

- Before this update, the firewall delete permission was missing in the service account for the destroy process. As a consequence, the destroy process ran indefinitely due to pending firewall deletions. With this release, the required `compute.firewalls.delete` permission for firewalls in the destroy process is added. As a result, the destroy process no longer runs indefinitely, which improves the efficiency of the delete operation. ([OCPBUGS-65512](https://issues.redhat.com/browse/OCPBUGS-65512))

- Before this update, the Ironic API advertised an unreachable IP despite being routable. As a consequence, the unreachable Ironic API caused service disruption. With this release, the Ironic API advertised IP is now checked for reachability, in addition to routability. As a result, the unreachable Ironic API IP does not cause disruptions. ([OCPBUGS-65518](https://issues.redhat.com/browse/OCPBUGS-65518))

- Before this update, primary NIC deletion failure occurred in Red Hat OpenStack Platform (RHOSP) due to policy prevention before instance deletion in the old `cluster-api-provider-openstack` version. As a consequence, instance deletion failed on RHOSP cloud providers with custom policies. With this release, we moved port deletion after instance deletion in `cluster-api-provider-openstack`. As a result, primary NICs are not prevented from deletion on RHOSP cloud providers, which allows successful instance deletion. ([OCPBUGS-65712](https://issues.redhat.com/browse/OCPBUGS-65712))

- Before this update, when opening a terminal to a running pod, the session was disconnected whenever the annotations of the pod changed. With this release, the terminal session does not disconnect when this metadata is changed. ([OCPBUGS-65776](https://issues.redhat.com/browse/OCPBUGS-65776))

- Before this update, an incorrect MAC address conflict from HPE Virtual NIC occurred. As a consequence, two `BareMetalHost` nodes remained stuck in inspection due to a conflict with a virtual NIC, which caused repeated lookup failures and prevented hardware inspection completion. With this release, disabling HPE Virtual NIC resolves the MAC address conflict, which allows the completion of the hardware inspection. ([OCPBUGS-65961](https://issues.redhat.com/browse/OCPBUGS-65961))

- Before this update, the `HostedCluster` command failed due to an invalid API server service with the `LoadBalancerSourceRanges` parameter when you set the `allowedCIDRBlocks`, `externalDns`, and `publicAndPrivate` parameters. As a consequence, a control plane failure occurred due to an invalid API `server` service configuration. With this release, the issue with API server service invalidity when setting the `allowedCIDRBlocks` parameter with the `externalDns` and `publicAndPrivate` parameters is fixed. As a result, the control plane does not fail when setting the `allowedCIDRBlocks` parameter with the `externalDns` and `publicAndPrivate` parameters ([OCPBUGS-66067](https://issues.redhat.com/browse/OCPBUGS-66067))

- Before this update, the OpenShift Container Platform console required the **Quick starts** feature to completely load before the console loaded. With this release, Quick starts load asynchronously, which optimizes the loading time of the OpenShift Container Platform console by about 30 to 50%. ([OCPBUGS-66258](https://issues.redhat.com/browse/OCPBUGS-66258))

- Before this update, during the cluster deletion got stuck during the inspection phase due to a power off stage transition. As a consequence, the cluster was not deleted. With this release, the bare-metal host (BMH) is prevented from getting stuck during deletion in a ZTP environment. As a result, the cluster removal is prevented from getting stuck during the inspection phase, which improves the efficiency of the ZTP environment. ([OCPBUGS-68369](https://issues.redhat.com/browse/OCPBUGS-68369))

- Before this update, the application selector on the **Topology** page was reset to `All applications` after you selected an application. With this release, you can successfully apply the application on the **Topology** page. ([OCPBUGS-69388](https://issues.redhat.com/browse/OCPBUGS-69388))

- Before this update, the systemd use in the container entry point prevented the ConfigMap mount from working correctly, which caused broken file permissions. As a consequence, users could not access config files due to the broken file permissions in the containers. With this release, the systemd entry point issue is resolved, which allows the config map mount with the correct file permissions. As a result, the file permissions are correct for the containers. ([OCPBUGS-69669](https://issues.redhat.com/browse/OCPBUGS-69669))

- Before this update, the instance architecture in worker machines did not match the Amazon Machine Images (AMI) architecture, which caused a mismatch. As a consequence, installation failure occurred on the arm64 architecture because of incorrect instance provisioning. With this release, the architecture mismatch is resolved. As a result, AMI architecture installations are successful. ([OCPBUGS-69965](https://issues.redhat.com/browse/OCPBUGS-69965))

- Before this update, the Ironic image default `IRONIC_CACERT_FILE` was a read-only path, which caused failure when you copied cert files for self-signed certificates. As a consequence, cert files were not copied because of the read-only path in the Ironic image. With this release, the `IRONIC_CACERT_FILE` default path is changed from read-only to `CUSTOM_CONFIG_DIR`. As a result, the Ironic image successfully copies cert files in self-signed scenarios. ([OCPBUGS-70156](https://issues.redhat.com/browse/OCPBUGS-70156))

- Before this update, Ironic wrote to the Read-only `/certs/ca/ironic` path because of a missing `ironic-ca-cert` path setting. As a consequence, deployment failed. With this release, Ironic does not write to the Read-only path, which improves system stability. ([OCPBUGS-70163](https://issues.redhat.com/browse/OCPBUGS-70163))

- Before this update, the storage Operator did not create the required `RoleBinding` value for Prometheus in the `openshift-cluster-csi-drivers` namespace, which caused the monitoring of the CSI driver namespace to fail and prevented metric collection. With this release, the storage Operator creates the `RoleBinding` value for the Prometheus Service Account in the {openshift-cluster-csi-drivers} namespace. As a result, CSI drivers are successfully monitored during HyperShift Microsoft Azure Kubernetes Service (AKS) runs. ([OCPBUGS-72509](https://issues.redhat.com/browse/OCPBUGS-72509))

- Before this update, Amazon Web Services (AWS) inconsistency caused an instance ID leak because of checks that were not updated in status. As a consequence, machine creation led to instance leaks because of the inconsistent AWS responses. With this release, the instance ID storage inconsistency in the machine creation is fixed. As a result, VM leaks do not occur, which ensures consistent machine creation. ([OCPBUGS-72523](https://issues.redhat.com/browse/OCPBUGS-72523))

- Before this update, when you installed on Amazon Web Services (AWS) where the installation program provisions the Virtual Private Cloud (VPC), a potential mismatch could occur in the subnet information in the AWS Availability Zone between the machine set custom resources for control plane nodes and their corresponding EC2 instances. As a consequence, where the control plane nodes were spread across three Availability Zones, and one was recreated, the discrepancy could result in an unbalanced control plane as two nodes occurred within the same Availability Zone. With this release, the subnet Availability Zone information is the same in the machine set custom resources and in the EC2 instances. ([OCPBUGS-73773](https://issues.redhat.com/browse/OCPBUGS-73773))

- Before this update, catalog sync triggered high I/O on masters, and caused etcd leader election and TTL counter resets. As a consequence, catalog sync caused high I/O and etcd events persistence, which affected user cluster performance. With this release, catalog sync duration is reduced from 10 minutes to four hours. As a result, I/O load and etcd events are reduced and catalog sync duration is minimized. ([OCPBUGS-73881](https://issues.redhat.com/browse/OCPBUGS-73881))

- Before this update, when navigating to the Software Catalog page with the **Devfiles** category disabled, the page showed a Devfile-related error in a disconnected cluster. With this release, this error is not shown. ([OCPBUGS-74157](https://issues.redhat.com/browse/OCPBUGS-74157))

- Before this update, upgrading to OpenShift Container Platform 4.18 caused loss of network connectivity for VM pods using `ovn-k8s-cni-overlay` localnet NetworkAttachmentDefinitions. As a consequence, VM network connectivity was lost during the upgrade, requiring pod or VM restarts. With this release, the upgrade process fix includes logical switch port creation for VMs during the 4.18 upgrade. As a result, VMs maintain network connectivity during and after upgrading to OpenShift Container Platform 4.18. ([OCPBUGS-74267](https://issues.redhat.com/browse/OCPBUGS-74267))

- Before this update, a duplicate channel in `catalog.json` caused a mirroring failure. As a consequence, mirroring operation failed for some Operators due to a duplicate channel error. With this release, the mirroring issue is fixed. As a result, mirroring to enclaves succeeds without duplicate channel errors in version 4.21.0 and later. ([OCPBUGS-74577](https://issues.redhat.com/browse/OCPBUGS-74577))

- Before this update, the `DaemonSet` objects incorrectly used the status field, which caused a message that displayed `0 of pods`. As a consequence, incorrect pod counts occurred for the `DaemonSets` objects. With this release, the `DaemonSet` status replicas are correctly displayed. ([OCPBUGS-74587](https://issues.redhat.com/browse/OCPBUGS-74587))

- Before this update, the Control Plane Machine Set Operator did not detect changes to the `throughputMib` field in the `AWSMachineProviderConfig` custom resource (CR). As a consequence, the Control Plane Machine Set had incorrect default values for this parameter and did not support increasing the throughput of gp3 storage volumes in an AWS cluster. With this release, the internal API definitions used by the Control Plane Machine Set Operator are updated to recognize the `throughputMib` field. As a result, the Control Plane Machine Set Operator now identifies, reconciles, and applies changes to the `throughputMib` field. ([OCPBUGS-74588](https://issues.redhat.com/browse/OCPBUGS-74588))

- Before this update, static pods terminated prematurely due to an ignored `priorityClassName` field in kubelet. As a consequence, long shutdown times and storage issues occurred in Single Node single-node OpenShift environments. With this release, the static pod shutdown order is fixed. As a result, long shutdown times and storage layer issues are reduced in single-node OpenShift environments. ([OCPBUGS-74621](https://issues.redhat.com/browse/OCPBUGS-74621))

- Before this update, unexpected issues occurred during the initial provisioning of a `HostedCluster` resource. With this release, the system uses the `ControlPlaneComponent` resource to ensure that the `HostedCluster` resource is available only after all control plane components have been successfully rolled out. As a result, the rollout status of each control plane component is accurately tracked, which reduces the risk of unexpected issues. ([OCPBUGS-74648](https://issues.redhat.com/browse/OCPBUGS-74648))

- Before this update, Google Cloud installations failed due to unspecified zones in the `us-south1` and `us-central1` regions, which caused installation issues. With this release, the GCP installer requires that you specify zones in `install-config` for regions with AI zones. As a result, Google Cloud installations do not fail in these specified regions. ([OCPBUGS-74672](https://issues.redhat.com/browse/OCPBUGS-74672))

### Updating

To update an OpenShift Container Platform 4.21 cluster to this latest release, see [Updating a cluster using the CLI](../updating/updating_a_cluster/updating-cluster-cli.xml#updating-cluster-cli).
