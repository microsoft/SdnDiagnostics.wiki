# Get-SdnMuxDistributedRouterIP

## SYNOPSIS
This cmdlet returns the Distributed Router IPs that are advertised on the MUX.

## SYNTAX

```
Get-SdnMuxDistributedRouterIP [[-VirtualIP] <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-SdnMuxDistributedRouterIP
```

### EXAMPLE 2
```
Get-SdnMuxDistributedRouterIP -VirtualIP 100.90.95.42
```

## PARAMETERS

### -VirtualIP
The Virtual IP address (VIP) of the resource.
If omitted, will return all VIPs programmed within the MUX driver.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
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
