# Remove-BrevoCrmAttribute

## SYNOPSIS
Deletes a CRM attribute from Brevo.

## SYNTAX

```
Remove-BrevoCrmAttribute [-Entity] <String> [-Attribute] <String> [-ProgressAction <ActionPreference>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Permanently deletes a custom CRM attribute identified by its entity type and attribute name.
Returns no content on success (HTTP 204).
Supports -WhatIf and -Confirm via SupportsShouldProcess.

## EXAMPLES

### EXAMPLE 1
```
Remove-BrevoCrmAttribute -Entity "deals" -Attribute "custom_field"
```

### EXAMPLE 2
```
Remove-BrevoCrmAttribute -Entity "companies" -Attribute "custom_field" -Confirm:$false
```

## PARAMETERS

### -Attribute
The name of the attribute to delete.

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

### -Entity
The entity type the attribute belongs to.
Valid values are "deals" and "companies".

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

## NOTES

## RELATED LINKS

[https://developers.brevo.com/reference/delete-an-attribute](https://developers.brevo.com/reference/delete-an-attribute)


