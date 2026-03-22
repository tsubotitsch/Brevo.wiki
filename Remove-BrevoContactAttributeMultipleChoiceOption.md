# Remove-BrevoContactAttributeMultipleChoiceOption

## SYNOPSIS
Remove one or more options from a multiple-choice contact attribute in Brevo.

## SYNTAX

```
Remove-BrevoContactAttributeMultipleChoiceOption [-Name] <String> [-OptionName] <Object>
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
The Remove-BrevoContactAttributeMultipleChoiceOption function deletes specified options
from a multiple-choice contact attribute.
Provide option identifiers or option values
depending on how options are represented in your installation.
The function sends a
DELETE request to the Brevo API endpoint for multi-choice options.

## EXAMPLES

### EXAMPLE 1
```
Remove-BrevoContactAttributeMultipleChoiceOption -Category normal -Name Tags -OptionIds 123,124
```

Removes options with ids 123 and 124 from the "Tags" multiple-choice attribute.

### EXAMPLE 2
```
Remove-BrevoContactAttributeMultipleChoiceOption -Category normal -Name Tags -Options "OptA","OptB"
```

Removes options with values "OptA" and "OptB" from the "Tags" attribute.

## PARAMETERS

### -Name
Name of the existing attribute (case-insensitive).

```yaml
Type: String
Parameter Sets: (All)
Aliases: attributeName

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OptionName
Name of the existing multiple-choice attribute option that you want to delete

```yaml
Type: Object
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

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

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

### Returns $true on success, $null on failure.
## NOTES

## RELATED LINKS

