# Test-SdnKIHostRootStoreNonRootCert

## SYNOPSIS
Validate the Cert in Host's Root CA Store to detect if any Non Root Cert exist

## SYNTAX

```
Test-SdnKIHostRootStoreNonRootCert [[-ComputerName] <String[]>] [[-Credential] <PSCredential>]
 [<CommonParameters>]
```

## DESCRIPTION
Validate the Cert in Host's Root CA Store to detect if any Non Root Cert exist.
Non Root Cert is the cert that Issuer not equal to Subject

## EXAMPLES

### EXAMPLE 1
```
Test-SdnKIHostRootStoreNonRootCert
```

### EXAMPLE 2
```
Test-SdnKIHostRootStoreNonRootCert -ComputerName 'Server01','Server02'
```

### EXAMPLE 3
```
Test-SdnKIHostRootStoreNonRootCert -ComputerName 'Server01','Server02' -Credential (Get-Credential)
```

## PARAMETERS

### -ComputerName
Type the NetBIOS name, an IP address, or a fully qualified domain name of one or more remote computers.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: $global:SdnDiagnostics.EnvironmentInfo.Server
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
Specifies a user account that has permission to perform this action.
The default is the current user.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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
