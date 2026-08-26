# Get-SdnServerCertificate

## SYNOPSIS
Returns the certificate used by the SDN Host Agent.

## SYNTAX

```
Get-SdnServerCertificate [-NetworkControllerOid] [<CommonParameters>]
```

## DESCRIPTION
This cmdlet retrieves the certificate used by the SDN Host Agent from the local machine's personal certificate store.
It reads the certificate's common name (CName) from the registry and searches for the corresponding certificate in the 'Cert:\LocalMachine\My' store.

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -NetworkControllerOid
Switch indicating to include the Network Controller OID when searching for the certificate.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
