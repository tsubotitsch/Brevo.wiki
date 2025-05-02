---
Category: Commands
external help file: Brevo-help.xml
Module Name: Brevo
online version:
schema: 2.0.0
Type: Command
---

# Add-ContactListMember

## SYNOPSIS
Adds members to a specified contact list in Brevo.

## SYNTAX

### AddContactToListByEmails
```
Add-ContactListMember -listId <Int32> -emails <String[]> [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### AddContactToListByIds
```
Add-ContactListMember -listId <Int32> [-ids <Int32[]>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### AddContactToListByExtIds
```
Add-ContactListMember -listId <Int32> [-extids <Int32[]>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
The Add-ContactListMember function allows you to add contacts to a specific contact list in Brevo. 
You can add contacts using their email addresses, IDs, or external IDs (EXTID attributes). 
The function supports adding up to 150 contacts in a single request.

## EXAMPLES

### EXAMPLE 1
```
# Example 1: Add contacts to a list using email addresses
Add-ContactListMember -listId 123 -emails @("example1@example.com", "example2@example.com")
```

# Example 2: Add contacts to a list using contact IDs
Add-ContactListMember -listId 123 -ids @(101, 102, 103)

# Example 3: Add contacts to a list using external IDs
Add-ContactListMember -listId 123 -extids @(201, 202, 203)

## PARAMETERS

### -emails
An array of email addresses to add to the contact list. 
This parameter is mandatory when using the "AddContactToListByEmails" parameter set. 
You can pass a maximum of 150 email addresses in one request.

```yaml
Type: String[]
Parameter Sets: AddContactToListByEmails
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -extids
An array of external IDs (EXTID attributes) to add to the contact list. 
This parameter is optional and used with the "AddContactToListByExtIds" parameter set. 
You can pass a maximum of 150 EXTID attributes in one request.

```yaml
Type: Int32[]
Parameter Sets: AddContactToListByExtIds
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ids
An array of contact IDs to add to the contact list. 
This parameter is optional and used with the "AddContactToListByIds" parameter set. 
You can pass a maximum of 150 IDs in one request.

```yaml
Type: Int32[]
Parameter Sets: AddContactToListByIds
Aliases:

Required: False
Position: Named
Default value: None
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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### Object
### Returns the updated (success/failure) contact list object.
## NOTES
- Ensure that you provide at least one of the parameters: emails, ids, or extids.

## RELATED LINKS
