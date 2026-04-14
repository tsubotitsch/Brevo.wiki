# Set-BrevoCompanyLink

## SYNOPSIS
Links or unlinks contacts and deals to/from a company in Brevo CRM.

## SYNTAX

```
Set-BrevoCompanyLink [-Id] <String> [[-LinkContactIds] <Int32[]>] [[-UnlinkContactIds] <Int32[]>]
 [[-LinkDealIds] <String[]>] [[-UnlinkDealIds] <String[]>] [-ProgressAction <ActionPreference>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
This cmdlet allows you to establish or remove links between a company and contacts or deals.

## EXAMPLES

### EXAMPLE 1
```
Set-BrevoCompanyLink -Id "123456" -LinkContactIds @(1, 2, 3)
```

Links three contacts to a company.

### EXAMPLE 2
```
Set-BrevoCompanyLink -Id "123456" -UnlinkDealIds @("deal1", "deal2")
```

Unlinks two deals from a company.

## PARAMETERS

### -Id
The unique ID of the company.
This parameter is mandatory.

```yaml
Type: String
Parameter Sets: (All)
Aliases: CompanyId

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkContactIds
An array of contact IDs to link to the company.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkDealIds
An array of deal IDs to link to the company.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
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

### -UnlinkContactIds
An array of contact IDs to unlink from the company.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UnlinkDealIds
An array of deal IDs to unlink from the company.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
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

[https://developers.brevo.com/reference/link-unlink-a-company](https://developers.brevo.com/reference/link-unlink-a-company)


