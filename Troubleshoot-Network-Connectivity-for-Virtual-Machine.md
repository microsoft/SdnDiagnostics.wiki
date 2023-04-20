## Description
In this troubleshooting guide, we will focus on troubleshooting connectivity of a private IP address of a resource.

## Validate Configuration State
When working with Windows Software Defined Networking, there are three planes that you should be aware of:
- **Management Plane**: This is the management applications such as SCVMM, Windows Admin Center (WAC), Network Resource Provider (NRP), and PowerShell that are used to communicate with the Network Controller Northbound API (NB API) to manage and configure the resources within the SDN fabric.
- **Control Plane**: This is Network Controllers and the related micro-services. The micro-services within Network Controller are responsible for configuring and maintaining the goal state of the resources within the dataplane. The Southbound API (SB API) is used to detect configurations, discover devices, and gather other information about your network. In addition, the Network Controller uses this to push configuration changes that you make via the Management plane.
- **Data Plane**: This is the Hypervisor layer in which the resources are deployed and configured. 

When troubleshooting, you need to work with the different planes to isolate where the problem may reside.

### Validate Control Plane
After deployment of your resource, we first need to check the provisioningState and configurationState of the resources within NC NB API.
- **provisioningState**: This is an indication of the state of the resource within Network Controller. If this resource provisioning failed, then investigation should be pursued within the control plane to understand why Network Controller was not able to allocate the resource.
- **configurationState**: This is the goal state reported by NCHostAgent to Network Controller. If this configuration state is reporting failures, then investigation would occur within the Dataplane to understand why NCHostAgent or Virtual Filtering Platform (VFP) was not able to program the resource.

1. Verify the NetworkInterface is reporting Success
```powershell
$resource = Get-SdnResource -NcUri https://ncnorthbound.sdn.lab -Resource NetworkInterfaces -ResourceId Contoso-VM1_Net_Adapter_0
$resource. Properties
```
![image](https://user-images.githubusercontent.com/18577812/233476074-e6fc6a7f-534c-4a67-a766-3b9607654317.png)

2. Verify the ipConfigurations are reporting Success
```powershell
$resource.properties.ipConfigurations
```
![image](https://user-images.githubusercontent.com/18577812/233476152-e8337eb4-efd9-42f5-aefc-e82945fcd7f2.png)

|ProvisioningState|ConfigurationState|Next Steps
|-|-|-|
|Failed|--|Refer to [Examine Network Controller Logs](Pending)
|Success|Failed|[Validate Data Plane](#validate-data-plane)
|Success|Success|[Validate Data Plane](#validate-data-plane)

### Validate Data Plane

## Network Security Groups

## Determine Datapath Routing

### East/West Datapath

### North/South Datapath

## Data Collection