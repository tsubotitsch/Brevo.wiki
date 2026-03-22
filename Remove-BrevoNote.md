# Remove-BrevoNote

## SYNOPSIS
Deletes a note from Brevo CRM.

## SYNTAX

```
Remove-BrevoNote [-Id] <String> [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Permanently deletes a note identified by its ID.
Calls DELETE /v3/crm/notes/:id.
Returns no content on success (HTTP 204).
Supports -WhatIf and -Confirm via SupportsShouldProcess.

## EXAMPLES

### EXAMPLE 1
```
Remove-BrevoNote -Id "61a5cd07ca1347c82306ad09"
```

### EXAMPLE 2
```
Remove-BrevoNote -Id "61a5cd07ca1347c82306ad09" -Confirm:$false
```

## PARAMETERS

### -Id
The unique ID of the note to delete.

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

[https://developers.brevo.com/reference/delete-a-note](https://developers.brevo.com/reference/delete-a-note)


