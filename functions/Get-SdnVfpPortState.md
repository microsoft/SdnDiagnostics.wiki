# Get-SdnVfpPortState

## SYNOPSIS
Returns the current VFP port state for a particular port Id.

## SYNTAX

```
Get-SdnVfpPortState [-PortId] <Guid> [<CommonParameters>]
```

## DESCRIPTION
Executes 'vfpctrl.exe /get-port-state /port $PortId' to return back the current state of the port specified.

## EXAMPLES

### EXAMPLE 1
```
Get-SdnVfpPortState -PortId 3DC59D2B-9BFE-4996-AEB6-2589BD20B559
```

## PARAMETERS

### -PortId
The Port ID GUID for the network interface.

```yaml
Type: Guid
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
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
