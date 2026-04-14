# Get-BrevoCrmAttribute

## SYNOPSIS
Retrieves CRM attributes for deals or companies.

## SYNTAX

```
Get-BrevoCrmAttribute [-Entity] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoCrmAttribute cmdlet retrieves custom attributes for CRM resources, specifically for deals and companies.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoCrmAttribute -Entity "deals"
```

Retrieves all custom attributes for deals.

### EXAMPLE 2
```
Get-BrevoCrmAttribute -Entity "companies"
```

Retrieves all custom attributes for companies.

## PARAMETERS

### -Entity
The entity type to retrieve attributes for.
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

[https://developers.brevo.com/reference/get-attributes](https://developers.brevo.com/reference/get-attributes)


