---
Category: Commands
external help file: Brevo-help.xml
Module Name: Brevo
online version:
schema: 2.0.0
Type: Command
---

# Get-Contact

## SYNOPSIS
Retrieves contact information from the Brevo API based on specified parameters.

## SYNTAX

```
Get-Contact [[-Id] <String>] [[-email] <String>] [[-limit] <Int32>] [[-offset] <Int32>] [[-sort] <String>]
 [[-modifiedSince] <Object>] [[-createdSince] <Object>] [[-segmentId] <Int32>] [[-listId] <Int32[]>]
 [[-filter] <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-Contact function is used to fetch contact details from the Brevo API. 
It supports various filters and query parameters to customize the results, 
such as filtering by ID, creation/modification date, list IDs, segment IDs, 
and sorting options.

## EXAMPLES

### EXAMPLE 1
```
# Retrieve a contact by ID
Get-Contact -Id "12345"
```

### EXAMPLE 2
```
# Retrieve contacts created since a specific date
Get-Contact -createdSince "2023-01-01"
```

### EXAMPLE 3
```
# Retrieve contacts with a specific filter
Get-Contact -filter 'equals(FIRSTNAME,"John")'
```

## PARAMETERS

### -createdSince
Filters the contacts created after a given date-time (local time). 
The date-time should be URL-encoded.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -email
Email address of the contact.
This is mandatory if Id is not provided.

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

### -filter
Filters the contacts based on attributes.
The allowed operator is \`equals\`. 
For multiple-choice options, the filter applies an AND condition between the options. 
For category attributes, the filter works with both ID and value. 
Examples:
- \`filter=equals(FIRSTNAME,"Antoine")\`
- \`filter=equals(B1, true)\`
- \`filter=equals(DOB, "1989-11-23")\`
- \`filter=equals(GENDER, "1")\`
- \`filter=equals(GENDER, "MALE")\`
- \`filter=equals(COUNTRY,"USA, INDIA")\`

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
The unique identifier for the contact.
This can be an email ID (for EMAIL), 
phone ID (for SMS), or contact ID.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -limit
Specifies the number of documents per page.
Acceptable values are between 0 and 50. 
Defaults to 10 if not specified.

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
Filters the contacts by the ID(s) of the list(s).
Accepts an array of integers.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -modifiedSince
Filters the contacts modified after a given date-time (local time). 
The date-time should be URL-encoded.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -offset
Specifies the number of documents to skip.
Acceptable values are between 0 and 50. 
Defaults to 10 if not specified.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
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

### -segmentId
Filters the contacts by the ID of the segment.
Either \`listId\` or \`segmentId\` can be passed.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -sort
Sorts the results in ascending ("asc") or descending ("desc") order of record creation. 
The default order is "desc".

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
This function constructs a query string based on the provided parameters and 
makes a GET request to the Brevo API using the Invoke-BrevoCall function.

## RELATED LINKS
