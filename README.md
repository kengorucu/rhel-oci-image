# Build and launch a custom RHEL 9 image on OCI

Build and upload a custom RHEL 9 image directly from **Image Builder in the RHEL web console (Cockpit)**. Then use the **OCI Console** to check image compatibility and launch the instance.

Oracle and Red Hat demonstrated this Image Builder workflow on the x86_64 **BM.Standard3.64** shape using a RHEL 9.1 build host and a RHEL 9.0 target image. The original `rhel9.toml` in this repository matches the sample blueprint in that article. [Oracle's RHEL bare-metal walkthrough](https://blogs.oracle.com/cloud-infrastructure/bare-metal-servers-oci-red-hat-enterprise-linux)

Oracle's general BYOI documentation describes VM imports and says bare-metal BYOI is unsupported. The bare-metal steps below follow the RHEL-specific Image Builder example. For a different shape, newer RHEL release, or current production rollout, confirm the exact shape and RHEL combination in the Red Hat catalog and confirm the direct-upload launch path with Oracle before deployment. [OCI Bring Your Own Image](https://docs.oracle.com/en-us/iaas/Content/Compute/References/bringyourownimage.htm) · [Red Hat Ecosystem Catalog](https://catalog.redhat.com/en/cloud/detail/220207)

## Before you start

- **Build host.** Use an updated, registered x86_64 RHEL 9 system with BaseOS and AppStream access. Image Builder must already appear in Cockpit, and you need administrative access or membership in the `weldr` group. Red Hat lists a minimum of two CPU cores, 4 GiB RAM, and 20 GiB free in the filesystem containing `/var/cache`. [Red Hat Image Builder setup](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/composing_a_customized_rhel_system_image/installing-composer_composing-a-customized-rhel-system-image)
- **OCI upload destination.** Have a private Object Storage bucket ready in the target region and collect its name, namespace, region identifier, compartment OCID, and tenancy OCID. The OCI user signing the upload needs permission to write objects to the bucket and import a Compute custom image. Ask your OCI administrator for the destination values and permissions before starting. [OCI image policies](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/commonpolicies.htm)
- **OCI API signing key for direct upload.** Cockpit uses this key to authenticate its Object Storage upload and Compute image import requests as the OCI user. Have that user's OCID and the PEM private key for a signing key registered to the user. A build that you download from Cockpit can leave **Upload to OCI** unchecked and requires no OCI signing key. Enter the key only in your authorized Cockpit session. Keep it out of the blueprint and GitHub. For the later instance launch, have a compatible x86_64 shape, an available subnet, and an SSH public key. [OCI API signing keys](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm) · [OCI instance settings](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/launchinginstance.htm)

## 1. Choose the blueprint

| File | When to use it |
| --- | --- |
| [rhel9.toml](blueprints/rhel9.toml) | Use this for the bare-metal example. It targets RHEL 9.0, includes firmware iSCSI boot arguments, and suppresses automatic guest network configuration. Confirm the builder still offers the target release and matching package sources. |
| [rhel9-oci.toml](blueprints/rhel9-oci.toml) | Use this for the x86_64 VM path. It uses the build host's RHEL release and leaves networking and boot defaults to the OCI image type. |

For the bare-metal example, keep the original settings together. The sample uses firmware iSCSI at boot and expects the primary interface to be configured without cloud-init's network setup or a default wired profile created by NetworkManager. The VM blueprint leaves those guest mechanisms available. The original also sets `crashkernel=auto`. Red Hat documents the RHEL 9 defaults to use if you adapt the blueprint and require working crash dumps. [Oracle's bare-metal blueprint](https://blogs.oracle.com/cloud-infrastructure/bare-metal-servers-oci-red-hat-enterprise-linux) · [RHEL 9 kdump guidance](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/considerations_in_adopting_rhel_9/assembly_kernel_considerations-in-adopting-rhel-9)

## 2. Import the blueprint in Cockpit

1. Download [rhel9.toml](blueprints/rhel9.toml) for bare metal, or [rhel9-oci.toml](blueprints/rhel9-oci.toml) for a VM.
2. Sign in to your build host's Cockpit URL and open **Image Builder**. If the console shows limited access, switch to administrative access with an authorized account.
3. Select **Import blueprint**. Choose the TOML file under **Upload**, then select **Import**.
4. Open **rhel-90-image** for bare metal or **rhel9-oci** for a VM. Review **Packages** and **Customizations** and confirm the four iSCSI packages and the `sshd` and `kdump` services. [Red Hat blueprint import](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/composing_a_customized_rhel_system_image/creating-system-images-with-composer-web-console-interface_composing-a-customized-rhel-system-image)

## 3. Build and upload directly to OCI in Cockpit

1. Select **Create Image** for the imported blueprint. Some versions put this action under the blueprint's **Images** tab.
2. Under **Image output type**, select **Oracle Cloud Infrastructure (.qcow2)**. Select the **Upload to OCI** checkbox, enter the virtual disk size, then click **Next**.
3. Under **Upload to OCI – Authentication**, enter the OCI **User OCID** and provide the matching API signing **Private key**. If your wizard shows **Fingerprint**, enter the fingerprint listed for that same API signing key. Oracle’s walkthrough shows this field. [Oracle Image Builder upload example](https://blogs.oracle.com/cloud-infrastructure/bare-metal-servers-oci-red-hat-enterprise-linux)
4. Under **Upload to OCI – Destination**, enter these values and click **Next**.

   | Field | Value |
   | --- | --- |
   | **Image name** | The name you will look for under OCI Custom Images, for example `rhel9-oci-test`. |
   | **OCI bucket** | The private Object Storage bucket name. |
   | **Bucket namespace** | The Object Storage namespace shown for the bucket. |
   | **Bucket region** | The region identifier, for example `us-ashburn-1`. |
   | **Bucket compartment** | The compartment OCID for the bucket and the resulting custom image. |
   | **Bucket tenancy** | The bucket's OCI tenancy OCID. |

5. Review the details and select **Finish**. Wait for the build and upload to complete in **Images**. Image Builder sends the disk through Object Storage and requests the Compute custom image import as part of the workflow. [Red Hat direct upload to OCI](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/composing_a_customized_rhel_system_image/creating-cloud-images-with-composer_composing-a-customized-rhel-system-image)

## 4. Enable the target shape and launch in the OCI Console

1. Select the region and compartment entered in Cockpit. Go to **Compute → Custom Images**, find the image by name, and wait for it to show **Available**.
2. For an E6 Ax Standard bare-metal deployment, open the custom image, select **Edit details**, and choose **BM.Standard.E6.Ax.192** under compatible shapes when that option is available for the image. If your capacity is on the DenseIO variant, look for **BM.DenseIO.E6.Ax.192**. Save the selection. Verify support for the exact shape and RHEL release before launch. Oracle’s published walkthrough used **BM.Standard3.64** as its example. [OCI Compute shapes](https://docs.oracle.com/en-us/iaas/Content/Compute/References/computeshapes.htm) · [Oracle bare-metal shape selection example](https://blogs.oracle.com/cloud-infrastructure/bare-metal-servers-oci-red-hat-enterprise-linux)
3. From the image details page, select **Create instance**. Confirm the uploaded image is selected. Choose the validated **Bare metal** shape for the original blueprint, or a compatible **Virtual machine** shape for `rhel9-oci.toml`. Select the availability domain and a subnet reachable from your management network.
4. Under **Add SSH keys**, provide your SSH public key. Select **Create** and wait for **Running**. Check the shape and primary VNIC on the instance details page. For the published bare-metal example, the SSH username is `cloud-user`.
5. Use **Console history** to look for a RHEL login prompt and boot errors. A successful SSH login using the launch key verifies both guest network access and SSH key provisioning. [OCI custom image launch](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/custom-images-launch.htm) · [OCI console history](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/displayingconsole.htm)

## 5. Update the launched host to the latest RHEL 9 release

After confirming that the instance boots and you can sign in, update **the launched host**. The latest RHEL 9 minor release as of December 21, 2026 is **9.9**. Check Red Hat’s release list for newer releases when following this guide. [Red Hat Enterprise Linux release dates](https://access.redhat.com/kb/red-hat-enterprise-linux-release-dates)

1. Open **Cockpit on the launched host** with an administrative account. If Cockpit or **Software Updates** is missing, have the host administrator enable the web console and its software updates feature on that host. [RHEL web console setup](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_systems_using_the_rhel_9_web_console/getting-started-with-the-rhel-9-web-console_system-management-using-the-rhel-9-web-console)
2. Confirm the host can reach its approved RHEL update source. For a host that uses Red Hat Subscription Management, open **Subscriptions** and register with the approved activation key and organization ID if needed. Confirm that the update source offers current RHEL 9 **BaseOS** and **AppStream** packages. If your organization pins the minor release or controls the permitted content in Satellite, have the repository administrator approve and enable the move to the current RHEL 9 release before continuing. [RHEL web console subscriptions](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_systems_using_the_rhel_9_web_console/managing-subscriptions-in-the-web-console_system-management-using-the-rhel-9-web-console) · [Red Hat release locks](https://access.redhat.com/kb/238533)
3. Open **Software Updates**, check for updates, and select **Install all updates**. Wait for the update to finish. Restart the host in your maintenance window when Cockpit prompts for a reboot. Keep OCI console access available for the first boot after the update. [Red Hat web console update procedure](https://docs.redhat.com/en-us/documentation/red_hat_enterprise_linux/9/pdf/managing_systems_using_the_rhel_9_web_console/Red_Hat_Enterprise_Linux-9-Managing_systems_using_the_rhel_9_web_console-en-US.pdf#page=24)
4. After reconnecting, verify the RHEL release and running kernel in **Overview**. Reopen **Software Updates** to confirm the transaction succeeded. For bare metal, also confirm the updated kernel boots from the expected disk and the primary interface and SSH are reachable.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| Image Builder is missing in Cockpit | Confirm the host has the Cockpit plug-in and that your account has access. |
| Import or build fails in Cockpit | Check the target release and package availability. If reproducing RHEL 9.0, the builder must have access to the matching package sources. Use **Download logs** from the image’s menu if available. |
| The OCI output type or upload checkbox is missing | Check that Cockpit is connected to a supported x86_64 RHEL Image Builder host and ask the host administrator to check the installed Image Builder version. |
| Build succeeds but upload or import fails | Use **Download logs** in Cockpit if available. Check that the API key matches the user, the bucket values match the destination, and the signing user has the required Object Storage and Compute permissions. If OCI shows the image in **Importing** or **Failed**, inspect its work request. |
| The image is unavailable for the selected shape | Check the image’s compatible shapes and confirm RHEL support for the shape and version in the [Red Hat Ecosystem Catalog](https://catalog.redhat.com/cloud/detail/216977). |
| OCI reports Running but boot or SSH is unclear | Review console history, the primary VNIC, and security rules. For the bare-metal blueprint, check the firmware iSCSI boot and primary interface configuration. For the VM blueprint, check guest DHCP and cloud-init. |

Keep build outputs and credentials in approved storage. The GitHub repo contains the blueprints and this guide.

## Redwood webpage

Open [docs/index.html](docs/index.html) in a browser to read the guide and inspect both blueprints. The page uses Oracle Red `#C74634` and uses Oracle Sans when it is installed locally.

To publish it after pushing the repo, select **Settings → Pages → Deploy from a branch**, then choose **main** and **/docs**. [GitHub Pages publishing settings](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
