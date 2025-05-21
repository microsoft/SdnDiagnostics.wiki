# Get-SdnFabricInfrastructureResult

## SYNOPSIS
Returns the results that have been saved to cache as part of running Debug-SdnFabricInfrastructure.

## SYNTAX

```
Get-SdnFabricInfrastructureResult [[-Role] <String>] [[-Name] <String>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-SdnFabricInfrastructureResult
```

### EXAMPLE 2
```
Get-SdnFabricInfrastructureResult -Role Server
```

### EXAMPLE 3
```
Get-SdnFabricInfrastructureResult -Role Server -Name 'Test-SdnServiceState'
```

## PARAMETERS

### -Role
The name of the SDN role that you want to return test results from within the cache.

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

### -Name
The name of the test results you want to examine.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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
