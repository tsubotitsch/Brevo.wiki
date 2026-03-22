# Update-BrevoNote

## SYNOPSIS
Updates an existing note in Brevo CRM.

## SYNTAX

```
Update-BrevoNote [-Id] <String> [-Text] <String> [[-CompanyIds] <String[]>] [[-ContactIds] <Int32[]>]
 [[-DealIds] <String[]>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Updates the content and/or linked entities (companies, contacts, deals) of a
note identified by its ID.
Calls PATCH /v3/crm/notes/:id.
Returns no content on success (HTTP 204).

## EXAMPLES

### EXAMPLE 1
```
Update-BrevoNote -Id "61a5cd07ca1347c82306ad09" -Text "Follow-up scheduled for next week."
```

### EXAMPLE 2
```
Update-BrevoNote -Id "61a5cd07ca1347c82306ad09" -Text "Linked to deal and contact." -DealIds @("61a5ce58c5d4795761045990") -ContactIds @(1, 2)
```

## PARAMETERS

### -CompanyIds
Optional.
List of company IDs to link to the note.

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

### -ContactIds
Optional.
List of contact IDs (integers) to link to the note.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DealIds
Optional.
List of deal IDs to link to the note.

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

### -Id
The unique ID of the note to update.

```yaml
Type: String
Parameter Sets: (All)
Aliases: NoteId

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

### -Text
The updated text content of the note.
Must be between 1 and 3000 characters.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://developers.brevo.com/reference/update-a-note](https://developers.brevo.com/reference/update-a-note)


