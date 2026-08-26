# Invoke-SdnRemediationScript

## SYNOPSIS
Executes a remediation script from the scripts folder locally.

## SYNTAX

```
Invoke-SdnRemediationScript [-ScriptName] <String> [[-ArgumentList] <Object>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Invoke-SdnRemediationScript -ScriptName "ConfigureForwardOptimization.ps1" -ArgumentList @{AdapterName='Ethernet'}
```

### EXAMPLE 2
```
Invoke-SdnRemediationScript -ScriptName "ConfigureForwardOptimization.ps1" -ArgumentList @{AdapterName='Ethernet'; NoRestart=$false}
```

## PARAMETERS

### -ScriptName
The name of the remediation script to execute (with or without .ps1 extension).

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

### -ArgumentList
Arguments to pass to the remediation script.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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
