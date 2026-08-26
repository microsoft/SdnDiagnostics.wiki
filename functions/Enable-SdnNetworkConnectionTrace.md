# Enable-SdnNetworkConnectionTrace

## SYNOPSIS
Enables network tracing for a specified network connection within a virtual gateway resource.

## SYNTAX

### RestCredential (Default)
```
Enable-SdnNetworkConnectionTrace -NetworkConnection <Object> -NcUri <Uri> [-OutputDirectory <String>]
 [-NcRestCredential <PSCredential>] [-Credential <PSCredential>] [-MaxTraceSize <Int32>] [<CommonParameters>]
```

### RestCertificate
```
Enable-SdnNetworkConnectionTrace -NetworkConnection <Object> -NcUri <Uri> [-OutputDirectory <String>]
 -NcRestCertificate <X509Certificate> [-Credential <PSCredential>] [-MaxTraceSize <Int32>] [<CommonParameters>]
```

## DESCRIPTION
Enables network tracing for a specified network connection within a virtual gateway resource by configuring the necessary trace mappings and initiating trace collection on the relevant infrastructure nodes.

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -NetworkConnection
Specifies the network connection object to enable tracing for.
This object is typically retrieved using the 'Get-SdnResource -Resource VirtualGateways'.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -NcUri
Specifies the Uniform Resource Identifier (URI) of the network controller that all Representational State Transfer (REST) clients use to connect to that controller.

```yaml
Type: Uri
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutputDirectory
Optional.
Specifies a specific path and folder in which to save the files.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: "$(Get-WorkingDirectory)\NetworkTraces"
Accept pipeline input: False
Accept wildcard characters: False
```

### -NcRestCertificate
Specifies the client certificate that is used for a secure web request to Network Controller REST API.
Enter a variable that contains a certificate or a command or expression that gets the certificate.

```yaml
Type: X509Certificate
Parameter Sets: RestCertificate
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -NcRestCredential
Specifies a user account that has permission to access the northbound NC API interface.
The default is the current user.

```yaml
Type: PSCredential
Parameter Sets: RestCredential
Aliases:

Required: False
Position: Named
Default value: [System.Management.Automation.PSCredential]::Empty
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
Specifies a user account that has permission to access the infrastructure nodes.
The default is the current user.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: [System.Management.Automation.PSCredential]::Empty
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxTraceSize
Optional.
Specifies the maximum size in MB for saved trace files.
If unspecified, the default is 1536.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 1536
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
