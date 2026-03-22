# New-BrevoContactAttributeMultipleChoiceOption

## SYNOPSIS
Add one or more options to a multiple-choice contact attribute in Brevo.

## SYNTAX

```
New-BrevoContactAttributeMultipleChoiceOption [[-Category] <String>] [-Name] <String> [-Option] <Object>
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
The New-BrevoContactAttributeMultipleChoiceOption function adds options to an existing
multiple-choice contact attribute.
This implementation delegates to
\`Update-BrevoContactAttribute\`.

## EXAMPLES

### EXAMPLE 1
```
New-BrevoContactAttributeMultipleChoiceOption -Category normal -Name Tags -Option 'OptA'
```

Adds option 'OptA' to the multiple-choice attribute \`Tags\`.

### EXAMPLE 2
```
New-BrevoContactAttributeMultipleChoiceOption -Name Tags -Option @('OptA','OptB')
```

Adds two options to the multiple-choice attribute \`Tags\`.

## PARAMETERS

### -Category
Category of the attribute

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: Normal
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The name of the contact attribute (will be converted to uppercase)

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Option
Array of options to add.
The structure depends on API expectations: typically an array
of strings or objects containing \`value\`/\`label\` pairs.
Example: @('OptA','OptB') or @(@{label='A'; value='a'})

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: True (ByValue)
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

### Returns the API response object on success, or $null on failure.
## NOTES

## RELATED LINKS

