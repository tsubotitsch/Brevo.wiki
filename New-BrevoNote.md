# New-BrevoNote

## SYNOPSIS
Creates a new note in Brevo CRM.

## SYNTAX

```
New-BrevoNote [-Text] <String> [[-ContactIds] <Int32[]>] [[-DealIds] <String[]>] [[-CompanyIds] <String[]>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The New-BrevoNote cmdlet creates a new note in Brevo CRM.
You can associate the note with contacts, deals, or companies by providing their respective IDs.

## EXAMPLES

### EXAMPLE 1
```
New-BrevoNote -Text "Followed up with the customer regarding the new proposal." -ContactIds 123 -DealIds "61a5e...","61a5f..."
```

Creates a new note and links it to contact 123 and two deals.

## PARAMETERS

### -CompanyIds
An array of company IDs to link to the note.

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

### -ContactIds
An array of contact IDs to link to the note.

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

### -DealIds
An array of deal IDs to link to the note.

```yaml
Type: String[]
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

### -Text
The text content of the note.
This parameter is mandatory and must be between 1 and 3000 characters.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://developers.brevo.com/reference/create-a-note](https://developers.brevo.com/reference/create-a-note)


