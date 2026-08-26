# Show-SdnGatewayUtilization

## SYNOPSIS
Displays a report of gateway utilization statistics across the SDN fabric.

## SYNTAX

### RestCredential (Default)
```
Show-SdnGatewayUtilization -NcUri <Uri> [-OutputDirectory <String>] [-NcRestCredential <PSCredential>]
 [-Credential <PSCredential>] [<CommonParameters>]
```

### RestCertificate
```
Show-SdnGatewayUtilization -NcUri <Uri> [-OutputDirectory <String>] [-NcRestCertificate <X509Certificate>]
 [-Credential <PSCredential>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Show-SdnGatewayUtilization -NcUri 'https://contoso-nc01.contoso.com:443' -OutputDirectory 'C:\Temp'
```

### EXAMPLE 2
```
Show-SdnGatewayUtilization -NcUri 'https://contoso-nc01.contoso.com:443'
```

### EXAMPLE 3
```
Show-SdnGatewayUtilization -NcUri 'https://contoso-nc01.contoso.com:443' -NcRestCredential (Get-Credential) -OutputDirectory 'C:\Temp'
```

### EXAMPLE 4
```
Show-SdnGatewayUtilization -NcUri 'https://contoso-nc01.contoso.com:443' -NcRestCertificate $cert -OutputDirectory 'C:\Temp'
```

## PARAMETERS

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
If specified, will export the report to the defined directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -NcRestCredential
Specifies a user account that has permission to perform this action against the Network Controller REST API.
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

### -NcRestCertificate
Specifies the client certificate that is used for a secure web request to Network Controller REST API.
Enter a variable that contains a certificate or a command or expression that gets the certificate.

```yaml
Type: X509Certificate
Parameter Sets: RestCertificate
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
{{ Fill Credential Description }}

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
