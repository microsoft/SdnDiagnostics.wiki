# Overview
Some SDN clusters can be exceptionally large with the number of nodes for each role. In these scenarios, `Start-SdnDataCollection` will limit how much data to collect which is enforced by the `-Limit` parameter. This parameter is optional and currently defaults to 16, meaning that the data collection will be limited to the first 16 nodes per role. This is designed to prevent excessive amounts of data being collected.

You can update the `-Limit` parameter, however there is no control on which node(s) will be selected as it will typically pick the first ones in the array alphabetically.

# Target specific nodes for data collection
To be more specific about which nodes the data is collected for, you can instead define the `-ComputerName` parameter which is a string array. The SdnDiagnostics module will automatically perform the mapping to identify the appropriate roles for each, and then process as normal.

Example:
```powershell
# this command is being executed on a Network Controller node directly
Get-SdnInfrastructureInfo
$computers = @()
$computers += $Global:SdnDiagnostics.EnvironmentInfo.NetworkController # will add all the network controllers
$computers += 'Host01','Host02' # will add specific computers

Start-SdnDataCollection -ComputerName $computers -IncludeLogs -FromDate (Get-Date).AddHours(-2)
```