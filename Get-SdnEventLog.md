# Get-SdnEventLog

## SYNOPSIS
Collect the Windows Event Logs for different SDN Roles.

## SYNTAX

```
Get-SdnEventLog [-Role] <SdnRoles> [-OutputDirectory] <FileInfo> [[-FromDate] <DateTime>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-SdnEventLog -OutputDirectory "C:\Temp\CSS_SDN"
```

### EXAMPLE 2
```
Get-SdnEventLog -OutputDirectory "C:\Temp\CSS_SDN" -FromDate (Get-Date).AddHours(-12)
```

## PARAMETERS

### -Role
The specific SDN role to collect windows event logs from.

```yaml
Type: SdnRoles
Parameter Sets: (All)
Aliases:
Accepted values: NetworkController, Gateway, Server, SoftwareLoadBalancer

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutputDirectory
Specifies a specific path and folder in which to save the files.

```yaml
Type: FileInfo
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -FromDate
Optional parameter that allows you to control how many hours worth of logs to retrieve from the system for the roles identified.
Default is 1 day.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: (Get-Date).AddDays(-1)
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
