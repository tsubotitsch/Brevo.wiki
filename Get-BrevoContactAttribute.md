# Get-BrevoContactAttribute

## SYNOPSIS
Retrieves contact attributes from the Brevo API.

## SYNTAX

```
Get-BrevoContactAttribute [[-Name] <String[]>] [[-Category] <String>] [[-Type] <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoContactAttribute function retrieves contact attributes from the Brevo API. 
It allows filtering by attribute name(s) if specified.
The function uses the 
Invoke-BrevoCall helper function to make the API call.

## EXAMPLES

### EXAMPLE 1
```
# Retrieve all contact attributes
Get-BrevoContactAttribute
```

### EXAMPLE 2
```
Get-BrevoContactAttribute -Name "FirstName"
```

Retrieve a specific contact attribute by name

### EXAMPLE 3
```
Get-BrevoContactAttribute -Name @("FirstName", "LastName")
# or
Get-BrevoContactAttribute -Name "FirstName", "LastName"
```

# Retrieve multiple contact attributes by names

### EXAMPLE 4
```
Get-BrevoContactAttribute -Category normal -Type multiple-choice
```

# Retrieve all normal category multiple-choice contact attributes

## PARAMETERS

### -Category
The category of the contact attribute(s) to filter by.
Valid values are "normal", 
"transactional", "category", "calculated", and "global".
If not specified, attributes 
from all categories are returned.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: Normal
Accept pipeline input: False
Accept wildcard characters: False
```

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

### -Type
The type of the contact attribute(s) to filter by.
Valid values are "text", "date", 
"float", "boolean", and "multiple-choice".
If not specified, attributes of all types 
are returned.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### Returns an array of contact attribute objects.
## NOTES

## RELATED LINKS

