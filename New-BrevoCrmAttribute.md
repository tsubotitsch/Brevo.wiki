# New-BrevoCrmAttribute

## SYNOPSIS
Creates a new CRM attribute for deals or companies in Brevo.

## SYNTAX

```
New-BrevoCrmAttribute [-Entity] <String> [-Name] <String> [[-Label] <String>] [[-Type] <String>] [-IsRequired]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The New-BrevoCrmAttribute cmdlet creates a new custom attribute in Brevo CRM for use with deals or companies.

## EXAMPLES

### EXAMPLE 1
```
New-BrevoCrmAttribute -Entity "deals" -Name "custom_field" -Label "Custom Field" -Type "text"
```

Creates a new text attribute for deals.

### EXAMPLE 2
```
New-BrevoCrmAttribute -Entity "companies" -Name "contract_signed" -Label "Contract Signed" -Type "boolean" -IsRequired
```

Creates a required boolean attribute for companies.

## PARAMETERS

### -Entity
The entity type to create the attribute for.
Valid values are "deals" and "companies".
This parameter is mandatory.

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

### -IsRequired
Switch to mark this attribute as required.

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

### -Label
The display label for the attribute.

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

### -Name
The name of the attribute.
This parameter is mandatory.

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
The data type of the attribute (e.g., "text", "number", "date").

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://developers.brevo.com/reference/create-an-attribute](https://developers.brevo.com/reference/create-an-attribute)


