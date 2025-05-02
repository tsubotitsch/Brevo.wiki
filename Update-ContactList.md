---
Category: Commands
external help file: Brevo-help.xml
Module Name: Brevo
online version: https://developers.brevo.com/reference/updatecontact
https://developers.brevo.com/reference/updatebatchcontacts
schema: 2.0.0
Type: Command
---

# Update-ContactList

## SYNOPSIS
Updates a contact list by modifying its name or moving it to a different folder.

## SYNTAX

```
Update-ContactList [-listId] <Int32> [[-Name] <String>] [[-folderid] <Int32>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The \`Update-ContactList\` function allows you to update the properties of an existing contact list. 
You can either update the name of the list or move it to a different folder by specifying the folder ID. 
Only one of these properties (name or folderId) can be updated at a time.

## EXAMPLES

### EXAMPLE 1
```
# Update the name of a contact list with ID 123
Update-ContactList -listId 123 -Name "New List Name"
```

### EXAMPLE 2
```
# Move a contact list with ID 456 to a folder with ID 789
Update-ContactList -listId 456 -folderid 789
```

## PARAMETERS

### -folderid
The ID of the folder to which the contact list should be moved.
This parameter is optional. 
If specified, the list will be moved to the specified folder.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -listId
The ID of the contact list to update.
This parameter is mandatory.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The new name for the contact list.
This parameter is optional. 
If specified, the list's name will be updated.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
