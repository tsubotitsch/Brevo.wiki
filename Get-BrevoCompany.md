# Get-BrevoCompany

## SYNOPSIS
Retrieves companies from Brevo CRM.

## SYNTAX

### List (Default)
```
Get-BrevoCompany [-Limit <Int64>] [-Offset <Int64>] [-Sort <String>] [-SortBy <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ById
```
Get-BrevoCompany -Id <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoCompany cmdlet retrieves companies from Brevo CRM.
You can retrieve a single company by its ID or list multiple companies with optional filtering and pagination.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoCompany -Id "123456"
```

Retrieves a single company with ID 123456.

### EXAMPLE 2
```
Get-BrevoCompany -Limit 10 -Offset 0
```

Retrieves the first 10 companies.

## PARAMETERS

### -Id
The ID of the specific company to retrieve.
This parameter is mandatory when using the ById parameter set.

```yaml
Type: String
Parameter Sets: ById
Aliases: CompanyId

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
The maximum number of companies to return.
Default is 50.

```yaml
Type: Int64
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: 50
Accept pipeline input: False
Accept wildcard characters: False
```

### -Offset
The number of companies to skip for pagination.
Default is 0.

```yaml
Type: Int64
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: 0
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

### -Sort
The sort order for the results.
Valid values are "asc" or "desc".

```yaml
Type: String
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SortBy
The field to sort by.

```yaml
Type: String
Parameter Sets: List
Aliases:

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

[https://developers.brevo.com/reference/get-companies](https://developers.brevo.com/reference/get-companies)

[https://developers.brevo.com/reference/get-a-company](https://developers.brevo.com/reference/get-a-company)


