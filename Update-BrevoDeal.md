# Update-BrevoDeal

## SYNOPSIS
Updates an existing deal in Brevo CRM.

## SYNTAX

```
Update-BrevoDeal [-Id] <String> [[-Title] <String>] [[-Value] <Decimal>] [[-Currency] <String>]
 [[-Status] <String>] [[-StageId] <String>] [[-ExpectedCloseDate] <DateTime>]
 [[-ProbabilityPercentage] <Int32>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Updates the properties of a deal identified by its ID.

## EXAMPLES

### EXAMPLE 1
```
Update-BrevoDeal -Id "deal123" -Title "Updated Deal" -Value 75000
```

Updates the title and value of a deal.

## PARAMETERS

### -Currency
The updated currency.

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

### -ExpectedCloseDate
The updated expected close date.
Accepts any value parseable as a DateTime; sent to the API as ISO 8601.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
The unique ID of the deal to update.
This parameter is mandatory.

```yaml
Type: String
Parameter Sets: (All)
Aliases: DealId

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProbabilityPercentage
The updated probability percentage (0-100).

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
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

### -StageId
The updated stage ID.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Status
The updated status of the deal.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Title
The updated title of the deal.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Value
The updated value of the deal.

```yaml
Type: Decimal
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://developers.brevo.com/reference/update-a-deal](https://developers.brevo.com/reference/update-a-deal)


