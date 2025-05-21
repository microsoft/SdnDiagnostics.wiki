# Get-SdnConfigState

## SYNOPSIS
Gets the configuration state of the computer.

## SYNTAX

```
Get-SdnConfigState [[-Role] <String[]>] [-OutputDirectory] <FileInfo> [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-SdnConfigState -Role Server -OutputDirectory C:\Temp
```

### EXAMPLE 2
```
Get-SdnConfigState -Role NetworkController,Server -OutputDirectory C:\Temp
```

## PARAMETERS

### -Role
The SDN role of the computer.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: $Global:SdnDiagnostics.Config.Role
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutputDirectory
The directory to output the configuration state to.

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
