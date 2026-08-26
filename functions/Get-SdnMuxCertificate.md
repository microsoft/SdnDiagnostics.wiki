# Get-SdnMuxCertificate

## SYNOPSIS
Returns the certificate used by the SDN Load Balancer Mux.

## SYNTAX

```
Get-SdnMuxCertificate [-NetworkControllerOid] [<CommonParameters>]
```

## DESCRIPTION
Retrieves the certificate from the local machine's certificate store that is used by the SDN Load Balancer Mux.
It reads the certificate's common name (CN) from the registry and searches for the corresponding certificate in the 'Cert:\LocalMachine\My' store.

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -NetworkControllerOid
Switch to indicate if the certificate being retrieved uses the Network Controller OID.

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
