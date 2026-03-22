# Get-BrevoContactEmailCampaignStatistic

## SYNOPSIS
Retrieve email campaign statistics for a contact from Brevo.

## SYNTAX

### Id (Default)
```
Get-BrevoContactEmailCampaignStatistic [-Id <String>] [-Limit <Int32>] [-Offset <Int32>] [-Sort <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### Email
```
Get-BrevoContactEmailCampaignStatistic [-Email <String>] [-Limit <Int32>] [-Offset <Int32>] [-Sort <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoContactEmailCampaignStatistic function fetches email campaign statistics
for a given contact (by id or email) from the Brevo API.
It forwards the request to
\`Invoke-BrevoCall\` and returns the API result.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoContactEmailCampaignStatistic -Id 12345
```

Retrieve email campaign statistics for contact with id 12345.

### EXAMPLE 2
```
Get-BrevoContactEmailCampaignStatistic -Email "test@example.com" -Limit 10 -Offset 0
```

Retrieve first page (10 items) of campaign statistics for the given email.

## PARAMETERS

### -Email
Contact e-mail address.
Use this parameter when you want to lookup by email.

```yaml
Type: String
Parameter Sets: Email
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
Contact identifier (contact_id, email_id or phone_id).
Default parameter set.

```yaml
Type: String
Parameter Sets: Id
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
Number of items per page (optional).

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Offset
Offset for pagination (optional).

```yaml
Type: Int32
Parameter Sets: (All)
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
Sort order: \`asc\` or \`desc\` (optional).

```yaml
Type: String
Parameter Sets: (All)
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

### Returns the API response object with campaign statistics.
## NOTES

## RELATED LINKS

