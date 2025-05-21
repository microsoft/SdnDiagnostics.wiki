# New-SdnSelfSignedCertificate

## SYNOPSIS
Creates a new self-signed certificate for use with SDN fabric.

## SYNTAX

```
New-SdnSelfSignedCertificate [-Subject] <String> [[-CertStoreLocation] <String>] [-NotAfter] <DateTime>
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
New-SdnSelfSignedCertificate -Subject rest.sdn.contoso -CertStoreLocation Cert:\LocalMachine\My
```

## PARAMETERS

### -Subject
Specifies the string that appears in the subject of the new certificate.
This cmdlet prefixes CN= to any value that does not contain an equal sign.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CertStoreLocation
Specifies the certificate store in which to store the new certificate.
If paramater is not specified, defaults to Cert:\LocalMachine\My.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: Cert:\LocalMachine\My
Accept pipeline input: False
Accept wildcard characters: False
```

### -NotAfter
Specifies the date and time, as a DateTime object, that the certificate expires.
To obtain a DateTime object, use the Get-Date cmdlet.
The default value for this parameter is one year after the certificate was created.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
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
