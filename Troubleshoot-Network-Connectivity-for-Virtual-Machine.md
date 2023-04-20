## Description

## Validate Configuration State
When working with Windows Software Defined Networking, there are three planes that you should be aware of:
- **Management Plane**: This is the management applications such as SCVMM, Windows Admin Center (WAC), Network Resource Provider (NRP), and PowerShell that are used to communicate with the Network Controller Northbound API (NB API) to manage and configure the resources within the SDN fabric.
- **Control Plane**: This is Network Controllers and the related micro-services. The micro-services within Network Controller are responsible for configuring and maintaining the goal state of the resources within the dataplane. The Southbound API (SB API) is used to detect configurations, discover devices, and gather other information about your network. In addition, the Network Controller uses this to push configuration changes that you make via the Management plane.
- **Data Plane**: This is the Hypervisor layer in which the resources are deployed and configured. 

### Validate Control Plane

### Validate Data Plane

## Network Security Groups

## Determine Datapath Routing

### East/West Datapath

### North/South Datapath

## Data Collection