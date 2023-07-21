# Overview
This troubleshooting guide will cover the basics of understanding what tools are available for collecting logs related to networking issues for both infrastructure services and tenant resources.

**Sections in this article**
- [Network DataPath Troubleshooting](#network-datapath-troubleshooting)
    - [Troubleshooting Virtual Gateway (L3 / GRE / IPsec)](#troubleshooting-virtual-gateway-l3--gre--ipsec)
    - [Troubleshooting Load Balancer VIP or Inbound/Outbound NAT](#troubleshooting-load-balancer-vip-or-inboundoutbound-nat)
    - [Troubleshooting East/West Traffic Flow](#troubleshooting-eastwest-traffic-flow)
- [Provisioning or Configuration State Failures](#provisioning-or-configuration-state-failures)

# Network DataPath Troubleshooting
In situations where the traffic is not working as expected, such as unable to reach a VIP or VM is unable to reach an external resource, it's highly recommended to leverage `Test-NetConnection` (Windows) or `telnet` (Linux) to test the specific endpoint you are attempting to reach. This is because ping protocol is unreliable due to combination of factors such as OS firewalls, network firewalls, etc. and may result in troubleshooting an issue that does not actually exist. In addition, ping is typically blocked by default when attempting to ping a load balanced endpoint.

Regardless of the method used for generating the traffic, ensure that numerous requests are performed, what protocol (ICMP, TCP, UDP) or port number is being tested, and timestamp of the results. Doing a single request is not sufficient and good risk of not capturing the packet leading to false data analysis results. For ping, can add -t to make the ping infinite, otherwise if using `Test-NetConnection` or `Telnet`, then put them in a loop and capture 15-30 seconds of data. For example:
```powershell
while ($true) {Test-NetConnection -ComputerName xx.xx.xx.xx -Port 3389}
```

Other datapoints recommended during reproduction of issue:
- Network traces taken from source and destination
- IP address for source and destination

[Back to the top](#overview)

## Troubleshooting Virtual Gateway (L3 / GRE / IPsec)
```powershell
Get-SdnEnvironmentInfo -NetworkController 'SDN-NC01'
Start-SdnNetshTrace -ComputerName $Global:SdnDiagnostics.EnvironmentInfo.Gateway -Role Gateway

# if using IPsec, also need to capture traffic on the MUXes
# Start-SdnNetshTrace -ComputerName $Global:SdnDiagnostics.EnvironmentInfo.LoadBalancerMux -Role 'LoadBalancerMux'

# perform a repro of the issue

Stop-SdnNetshTrace -ComputerName $Global:SdnDiagnostics.EnvironmentInfo.Gateway
# Stop-SdnNetshTrace -ComputerName $Global:SdnDiagnostics.EnvironmentInfo.LoadBalancerMux
```

After you have generated the network traces, you can then pick them up automatically by running [Start-SdnDataCollection](/functions/Start-SdnDataCollection.md).
```powershell
# add LoadBalancerMux to -Role if using IPsec in previous step
Start-SdnDataCollection -Role NetworkController,Gateway -IncludeLogs -FromDate (Get-Date).AddHours(-1)
```

> NOTE: If you changed to use the non-default directory where the trace files are saved, the trace files will not be picked up automatically and must manually be collected.

[Back to the top](#overview)

## Troubleshooting Load Balancer VIP or Inbound/Outbound NAT
This scenario handles situations where you are encountering the following:
- Unable to access a Load Balancer VIP from external on-premises location
- Unable to access a Load Balancer VIP from a virtual machine deployed in seperate Virtual Network or Logical Network
- Unable to access external (on-premises or Internet) location from virtual machine deployed on Virtual Network or Logical Network

In these scenarios, traffic flow is not expected to route through a Virtual Gateway or Network Virtual Appliance (NVA) and will be handled directly by the Load Balancer Muxes.

The [Enable-SdnVipTrace](/functions/Enable-SdnVipTrace.md) will automate enabling tracing on the datapath nodes that the traffic will traverse. Once tracing is enabled, the cmdlet will pause to allow you to repro the issue. Once you have reproduced the problem, hit any key to continue to disable the traces.
```powershell
Enable-SdnVipTrace -VirtualIP xx.xx.xx.xx -NcUri https://nc.fqdn
```
Once the tracing has completed, you can pick up the trace files manually using [Copy-SdnFileFromComputer](/functions/Copy-SdnFileFromComputer.md) to copy the .etl files over to your workstation, or leverage [Start-SdnDataCollection](/functions/Start-SdnDataCollection.md) to pick up the network traces automatically.
```powershell
Start-SdnDataCollection -Role NetworkController,LoadBalancerMux -IncludeLogs -FromDate (Get-Date).AddHours(-1)
```

In addition, there is a `{VIP}_TraceMapping.json` file that is generated under the working directory on your workstation, that will include some valuable information for analyzing the network traces.

[Back to the top](#overview)

# Troubleshooting East/West Traffic Flow
This scenario handles situations where you are encountering the following:
- Unable to access private IP address of VM deployed on the same Virtual Network or Logical Network
- Unable to access private IP address of VM deployed on seperate Virtual Network or Logical Network

The first step will be to identify the Hyper-V host that the virtual machine(s) you are troubleshooting are hosted on. Once you have the Hyper-V hosts identified, you will perform network tracing using [Start-SdnNetshTrace](/functions/Start-SdnNetshTrace.md) and [Stop-SdnNetshTrace](/functions/Stop-SdnNetshTrace.md)

```powershell
Start-SdnNetshTrace -ComputerName 'HOST01','HOST02' -Role:Server

# repro your scenario
Stop-SdnNetshTrace -ComputerName 'HOST01','HOST02'
```

Once the tracing has completed, you can pick up the trace files manually using [Copy-SdnFileFromComputer](/functions/Copy-SdnFileFromComputer.md) to copy the .etl files over to your workstation, or leverage [Start-SdnDataCollection](/functions/Start-SdnDataCollection.md) to pick up the network traces automatically.
```powershell
Start-SdnDataCollection -Role NetworkController,Server -IncludeLogs -FromDate (Get-Date).AddHours(-1)
```

[Back to the top](#overview)

# Provisioning or Configuration State Failures
In any scenario where the Network Controller is reporting a state != to Success, you will want to examine the Network Controller logs to understand why it's not able to provision or achieve the desired configuration state.

In scenarios where the ProvisioningState is indicating failure, we can just collect the Network Controller role.
```powershell
Start-SdnDataCollection -Role 'NetworkController' -IncludeLogs
```

In scenarios where the ConfigurationState is indicating failure, you may need to  adjust the `-Role` with `Start-SdnDataCollection` to ensure we pick up the correct data points.

|Resource|Role(s)|
|-|-|
|AccessControlList|NetworkController,Server|
|Gateways|NetworkController,Gateway|
|GatewayPools|NetworkController,Gateway|
|LoadBalancerMuxes|NetworkController,LoadBalancerMux
|LoadBalancers|NetworkController,LoadBalancerMux,Server|
|LogicalNetworks|NetworkController,Server|
|NetworkInterfaces|NetworkController,Server|
|PublicIPAddress|NetworkController,LoadBalancerMux,Server|
|SecurityTags|NetworkController,Server|
|Servers|NetworkController,Server|
|RouteTables|NetworkController,Server|
|VirtualGateways|NetworkController,Gateway|
|VirtualNetworks|NetworkController,Server|

[Back to the top](#overview)
