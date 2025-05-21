# Set-SdnNetworkController

## SYNOPSIS
Sets network controller application settings.

## SYNTAX

### RestIPAddress
```
Set-SdnNetworkController -RestIpAddress <String> [-Credential <PSCredential>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### RestName
```
Set-SdnNetworkController [-RestName] [-Credential <PSCredential>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -RestIpAddress
Specifies the IP address on which network controller nodes communicate with the REST clients.
This IP address must not be an existing IP address on any of the network controller nodes.

```yaml
Type: String
Parameter Sets: RestIPAddress
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RestName
Switch parameter to configure the network controller application to use the server certificate's subject name as the REST endpoint name.

```yaml
Type: SwitchParameter
Parameter Sets: RestName
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
Specifies a user credential that has permission to perform this action.
The default is the current user.
Specify this parameter only if you run this cmdlet on a computer that is not part of the network controller cluster.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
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
