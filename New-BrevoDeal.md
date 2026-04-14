# New-BrevoDeal

## SYNOPSIS
Creates a new deal in Brevo CRM.

## SYNTAX

```
New-BrevoDeal [-Title] <String> [[-Value] <Decimal>] [[-Currency] <String>] [[-Status] <String>]
 [[-PipelineId] <String>] [[-StageId] <String>] [[-ExpectedCloseDate] <DateTime>]
 [[-ProbabilityPercentage] <Int32>] [[-LinkedContactIds] <Int32[]>] [[-LinkedCompanyIds] <String[]>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The New-BrevoDeal cmdlet creates a new deal in Brevo CRM.

## EXAMPLES

### EXAMPLE 1
```
New-BrevoDeal -Title "Enterprise Deal" -Value 50000 -Currency "USD" -PipelineId "pipe1"
```

Creates a new deal with a specific value and pipeline.

## PARAMETERS

### -Currency
The currency of the deal value (e.g., "USD", "EUR").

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

### -ExpectedCloseDate
The expected close date of the deal.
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

### -LinkedCompanyIds
An array of company IDs to link to the deal.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkedContactIds
An array of contact IDs to link to the deal.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PipelineId
The ID of the pipeline this deal belongs to.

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

### -ProbabilityPercentage
The probability of winning the deal (0-100).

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
The ID of the stage within the pipeline.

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
The status of the deal.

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

### -Title
The title of the deal.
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

### -Value
The monetary value of the deal.

```yaml
Type: Decimal
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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

[https://developers.brevo.com/reference/create-a-deal](https://developers.brevo.com/reference/create-a-deal)


