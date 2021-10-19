# Clear-SdnWorkingDirectory

## SYNOPSIS
Clears the contents of the directory specified

## SYNTAX

```
Clear-SdnWorkingDirectory [[-Path] <String[]>] [-Recurse] [-Force] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Clear-SdnWorkingDirectory
```

### EXAMPLE 2
```
Clear-SdnWorkingDirectory -Force -Recurse
```

### EXAMPLE 3
```
Clear-SdnWorkingDirectory -Path 'C:\Temp\SDN1','C:\Temp\SDN2' -Force -Recurse
```

## PARAMETERS

### -Path
Specifies a path of the items being removed.
Wildcard characters are permitted.
If ommitted, defaults to (Get-WorkingDirectory).

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: (Get-WorkingDirectory)
Accept pipeline input: False
Accept wildcard characters: False
```

### -Recurse
Indicates that this cmdlet deletes the items in the specified locations and in all child items of the locations.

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

### -Force
Forces the cmdlet to remove items that cannot otherwise be changed, such as hidden or read-only files or read-only aliases or variables.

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
