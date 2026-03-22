# Update-BrevoContactAttribute

## SYNOPSIS
Update an existing contact attribute in Brevo.

## SYNTAX

```
Update-BrevoContactAttribute [-Category] <String> [-Name] <String> [[-NewName] <String>] [[-Type] <String>]
 [[-Enumeration] <Object>] [[-MultiCategoryOption] <Object>] [[-Value] <Object>] [[-IsRecurring] <Boolean>]
 [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
The Update-BrevoContactAttribute function updates properties of an existing contact attribute in the Brevo
platform.
Only the provided properties are sent to the API; unspecified properties are left unchanged.

## EXAMPLES

### EXAMPLE 1
```
Update-BrevoContactAttribute -Category normal -Name FirstName -Type text
```

Updates the attribute "FirstName" in the "normal" category to type "text".

### EXAMPLE 2
```
Update-BrevoContactAttribute -Category normal -Name Status -Enumeration @{Active=1; Inactive=0}
```

Updates the enumeration for the "Status" attribute in the "normal" category.

## PARAMETERS

### -Category
Attribute category.
Valid values: "normal", "transactional", "category", "calculated", "global".

```yaml
Type: String
Parameter Sets: (All)
Aliases: attributeCategory

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Enumeration
Enumeration values (for category attributes).
Provide as a hashtable or array as required by the API.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IsRecurring
Boolean indicating whether the attribute is recurring (calculated/global).

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -MultiCategoryOption
Options for multiple-choice attributes, e.g.
@('Option1', 'Option2')

```yaml
Type: Object
Parameter Sets: (All)
Aliases: MultipleChoiceOption

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
Existing name of the attribute to update.

```yaml
Type: String
Parameter Sets: (All)
Aliases: attributeName

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -NewName
New name for the attribute.
Use if you want to rename the attribute.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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

### -Type
Type of the attribute.
Valid values: "text", "date", "float", "boolean", "multiple-choice", "id", "category".

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Value
Value used for calculated or global attributes.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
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

### Returns the updated attribute object on success, or $null on error.
## NOTES

## RELATED LINKS

