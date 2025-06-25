# Remove-BrevoContactAttribute

## SYNOPSIS
Removes a contact attribute from the Brevo system.

## SYNTAX

```
Remove-BrevoContactAttribute [-category] <String> [-Name] <String> [-ProgressAction <ActionPreference>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
The Remove-BrevoContactAttribute function deletes a specified contact attribute from a given category in the Brevo platform.
This operation is high impact and supports confirmation prompts.

## EXAMPLES

### EXAMPLE 1
```
Remove-BrevoContactAttribute -category "normal" -Name "FirstName"
```

Removes the "FirstName" attribute from the "normal" category.

## PARAMETERS

### -category
The category of the attribute to remove.
Valid values are: normal, transactional, category, calculated, global.

```yaml
Type: String
Parameter Sets: (All)
Aliases: AttributeCategory

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
The name of the contact attribute to remove (case-insensitive).

```yaml
Type: String
Parameter Sets: (All)
Aliases: AttributeName

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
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

### None. You cannot pipe objects to this function.
## OUTPUTS

### None. The function does not return any output.
## NOTES

## RELATED LINKS

