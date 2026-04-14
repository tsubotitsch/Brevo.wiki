# Get-BrevoDeal

## SYNOPSIS
Retrieves deals from Brevo CRM.

## SYNTAX

### List (Default)
```
Get-BrevoDeal [-Limit <Int64>] [-Offset <Int64>] [-Sort <String>] [-SortBy <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ById
```
Get-BrevoDeal -Id <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoDeal cmdlet retrieves deals from Brevo CRM.
You can retrieve a single deal by its ID or list multiple deals with optional filtering and pagination.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoDeal -Id "deal123"
```

Retrieves a single deal with ID deal123.

### EXAMPLE 2
```
Get-BrevoDeal -Limit 10 -Offset 0
```

Retrieves the first 10 deals.

## PARAMETERS

### -Id
The ID of the specific deal to retrieve.
This parameter is mandatory when using the ById parameter set.

```yaml
Type: String
Parameter Sets: ById
Aliases: DealId

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
The maximum number of deals to return.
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
The number of deals to skip for pagination.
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

[https://developers.brevo.com/reference/get-deals](https://developers.brevo.com/reference/get-deals)

[https://developers.brevo.com/reference/get-a-deal](https://developers.brevo.com/reference/get-a-deal)


