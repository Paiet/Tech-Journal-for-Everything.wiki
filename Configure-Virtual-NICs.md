### Configure Virtual NICs

Objectives:

-   Add and remove virtual network interface cards (vNICs)
-   Configure synthetic and legacy virtual network adapters Get-VMNetworkAdapter

Configure synthetic and legacy virtual network adapters Legacy:

-   Leagcy adapter aka emulated adapter vs Synthetic adapter w/ hardware acceleration that relies on integration services.
-   Compare Gen 1 & Gen 2 options
-   Gen 1 machines can only PXE boot with legacy adapters.
-   Guest virtual machines in Hyper-V can be configured to use legacy network adapters which is compatible to remote OS installation technologies like Microsoft Windows Deployment Services (WDS) or System Center. For example, a legacy network adapter can connect to WDS and download boot images for installing a Windows operating system image.
-   Right-click on PLABWIN803 > settings
-   Add Hardware section of the right details pane, select Legacy Network Adapter and click Add
-   Legacy Network Adapter section > Intel(R) 82574L Gigabit Network Connection - Virtual Switch
-   Select Enable virtual LAN identification >ok `Add-VMNetworkAdapter` `Set-VMNetworkAdapter -VMName DC01 -MaximumBandwidth 200000000`

Configure MAC Addresses ** Serverside**

-   Launch Virtual Switch Manager
-   On the Rt pane under Global Network Settings section click MAC Address Range
-   On this screen, you can define the range of MAC addresses that can be assigned to the virtual network adapters. Any change that you make to these will not affect the virtual network adapters that have already been configured with the MAC addresses.

Clientside

-   On indiviaul VM when machine is off, go under settings expand to advanced settings under adapter
-   Perfect for licencing for firewall compliance
-   Note spoofing option used for some load balancing options
-   Default is dynamic