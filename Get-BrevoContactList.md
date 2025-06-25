# Get-BrevoContactList

## SYNOPSIS
Retrieves contact lists or a specific contact list from Brevo.

## SYNTAX

### None (Default)
```
Get-BrevoContactList [-listName <String>] [-None] [-limit <Int32>] [-offset <Int32>] [-sort <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ByListId
```
Get-BrevoContactList [-listId <Int32>] [-limit <Int32>] [-offset <Int32>] [-sort <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ByFolderId
```
Get-BrevoContactList [-folderId <Int32>] [-listName <String>] [-limit <Int32>] [-offset <Int32>]
 [-sort <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoContactList function retrieves contact lists or a specific contact list based on the provided parameters. 
It supports filtering by list ID, folder ID, or retrieving all lists with optional pagination and sorting.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoContactList
```

Retrieve all contact lists with default pagination

### EXAMPLE 2
```
Get-BrevoContactList -listId 123
```

Retrieve a specific contact list by its ID

### EXAMPLE 3
```
Get-BrevoContactList -folderId 456
```

Retrieve contact lists from a specific folder

### EXAMPLE 4
```
Get-BrevoContactList -limit 20 -offset 10
```

Retrieve contact lists with pagination

## PARAMETERS

### -folderId
The ID of the folder to retrieve contact lists from.
Used with the "ByFolderId" parameter set.

```yaml
Type: Int32
Parameter Sets: ByFolderId
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -limit
The maximum number of documents to retrieve per page.
Accepts values from 0 to 50.
Defaults to 10.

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

### -listId
The ID of the specific contact list to retrieve.
Used with the "ByListId" parameter set.

```yaml
Type: Int32
Parameter Sets: ByListId
Aliases: Id

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -listName
The name of the contact list to retrieve.

```yaml
Type: String
Parameter Sets: None, ByFolderId
Aliases: Name

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -None
No specific filter applied

```yaml
Type: SwitchParameter
Parameter Sets: None
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -offset
The index of the first document of the page.
Defaults to 0.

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

### -sort
The sorting criteria for the retrieved contact lists.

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

### Returns a list of contact lists or a specific contact list based on the provided parameters.
## NOTES

## RELATED LINKS

