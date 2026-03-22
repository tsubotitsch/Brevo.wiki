# Update-BrevoContactFolder

## SYNOPSIS
Updates a contact folder in Brevo.

## SYNTAX

```
Update-BrevoContactFolder [-Id] <Int32> [-Name] <String> [-ProgressAction <ActionPreference>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
The Update-BrevoContactFolder function updates the name of an existing contact folder
in the Brevo platform.
This operation requires the folder ID and the new folder name.

## EXAMPLES

### EXAMPLE 1
```
Update-BrevoContactFolder -FolderId 123 -Name "Updated Folder Name"
```

Updates the folder with ID 123 to have the name "Updated Folder Name".

## PARAMETERS

### -Id
Id of the folder

```yaml
Type: Int32
Parameter Sets: (All)
Aliases: FolderId

Required: True
Position: 1
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The new name for the folder.
This parameter is mandatory.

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

### Returns $true on success (HTTP 204 No Content), or $null on failure.
## NOTES

## RELATED LINKS

[https://developers.brevo.com/reference/updatefolder-1](https://developers.brevo.com/reference/updatefolder-1)


