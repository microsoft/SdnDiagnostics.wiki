# Get-SdnCertificate

## SYNOPSIS
Returns a list of the certificates within the given certificate store.

## SYNTAX

### Default (Default)
```
Get-SdnCertificate -Path <String> [-NetworkControllerOid] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### Thumbprint
```
Get-SdnCertificate -Path <String> [-Thumbprint <String>] [-NetworkControllerOid]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### Subject
```
Get-SdnCertificate -Path <String> [-Subject <String>] [-NetworkControllerOid]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-SdnCertificate -Path "Cert:\LocalMachine\My"
```

## PARAMETERS

### -Path
Defines the path within the certificate store.
Path is expected to start with cert:\.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Subject
Specifies the subject of the certificate to search for.

```yaml
Type: String
Parameter Sets: Subject
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Thumbprint
Specifies the thumbprint of the certificate to search for.

```yaml
Type: String
Parameter Sets: Thumbprint
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -NetworkControllerOid
Optional parameter that filters the certificates based on the Network Controller OID.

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

### -ProgressAction
{{ Fill ProgressAction Description }}

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
