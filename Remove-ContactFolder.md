---
Category: Commands
external help file: Brevo-help.xml
Module Name: Brevo
online version:
schema: 2.0.0
Type: Command
---

# Remove-ContactFolder

## SYNOPSIS
Removes a contact folder by its ID.

## SYNTAX

```
Remove-ContactFolder [-folderId] <String> [-ProgressAction <ActionPreference>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
The Remove-ContactFolder function deletes a contact folder identified by its ID. 
It uses the DELETE HTTP method to send a request to the specified URI.

## EXAMPLES

### EXAMPLE 1
```
Remove-ContactFolder -folderId "12345"
This command removes the contact folder with the ID "12345".
```

### EXAMPLE 2
```
"12345" | Remove-ContactFolder
This command removes the contact folder with the ID "12345" by passing the ID 
through the pipeline.
```

### EXAMPLE 3
```
Get-ContactFolder -folderId "12345" | Remove-ContactFolder
This command retrieves the contact folder with the ID "12345" and then removes it.
```

## PARAMETERS

### -folderId
The unique identifier of the folder to be removed.
This parameter is mandatory 
and accepts a string value.
It can also be provided via pipeline by property name.

```yaml
Type: String
Parameter Sets: (All)
Aliases: Id

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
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

### System.String
### The function accepts a string input for the folderId parameter.
## OUTPUTS

### System.Object
### Returns the response object from the Invoke-BrevoCall function.
## NOTES
- This function supports ShouldProcess for safety, allowing you to confirm 
    the action before it is executed.
- ConfirmImpact is set to 'High', so you may be prompted for confirmation 
    depending on your PowerShell settings.

## RELATED LINKS
