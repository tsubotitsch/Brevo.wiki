---
Category: Commands
external help file: Brevo-help.xml
Module Name: Brevo
online version:
schema: 2.0.0
Type: Command
---

# Get-ContactAttribute

## SYNOPSIS
Retrieves contact attributes from the Brevo API.

## SYNTAX

```
Get-ContactAttribute [[-Name] <String[]>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-ContactAttribute function retrieves contact attributes from the Brevo API. 
It allows filtering by attribute name(s) if specified.
The function uses the 
Invoke-BrevoCall helper function to make the API call.

## EXAMPLES

### EXAMPLE 1
```
# Retrieve all contact attributes
Get-ContactAttribute
```

### EXAMPLE 2
```
# Retrieve a specific contact attribute by name
Get-ContactAttribute -Name "FirstName"
```

### EXAMPLE 3
```
# Retrieve multiple contact attributes by names
Get-ContactAttribute -Name @("FirstName", "LastName")
# or
Get-ContactAttribute -Name "FirstName", "LastName"
```

## PARAMETERS

### -Name
The name of the contact attribute(s) to filter by.
This parameter is case-insensitive 
and can accept a single string or an array of strings.
If not specified, all attributes 
are returned.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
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

## NOTES
- This function requires the Invoke-BrevoCall helper function to be defined and accessible.
- The "returnobject" parameter in the API call is set to "attributes" to specify the desired data to be returned.

## RELATED LINKS
