# New-BrevoContactFolder

## SYNOPSIS
Creates a new contact folder in Brevo.

## SYNTAX

```
New-BrevoContactFolder [-Name] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The New-BrevoContactFolder function creates a new contact folder in Brevo by sending a POST request to the /contacts/folders endpoint.

## EXAMPLES

### EXAMPLE 1
```
New-BrevoContactFolder -Name "MyNewFolder"
```

This command creates a new contact folder named "MyNewFolder".

## PARAMETERS

### -Name
The name of the contact folder to be created.
This parameter is mandatory.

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

### The function returns the created contact folder object.
## NOTES

## RELATED LINKS

