# Get-BrevoContact

## SYNOPSIS
Retrieves contact information from the Brevo API based on specified parameters.

## SYNTAX

### Id (Default)
```
Get-BrevoContact [-Id <String>] [-limit <Int32>] [-offset <Int32>] [-sort <String>] [-modifiedSince <Object>]
 [-createdSince <Object>] [-segmentId <Int32>] [-listId <Int32[]>] [-filter <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### Email
```
Get-BrevoContact [-email <String>] [-limit <Int32>] [-offset <Int32>] [-sort <String>]
 [-modifiedSince <Object>] [-createdSince <Object>] [-segmentId <Int32>] [-listId <Int32[]>] [-filter <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoContact function is used to fetch contact details from the Brevo API. 
It supports various filters and query parameters to customize the results, 
such as filtering by ID, creation/modification date, list IDs, segment IDs, 
and sorting options.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoContact -Id "12345"
```

Retrieve a contact by ID

### EXAMPLE 2
```
Get-BrevoContact -createdSince "2023-01-01"
```

Retrieve contacts created since a specific date

### EXAMPLE 3
```
Get-BrevoContact -filter 'equals(FIRSTNAME,"John")'
```

Retrieve contacts with a specific filter

## PARAMETERS

### -createdSince
Filters the contacts created after a given date-time (local time). 
The date-time should be URL-encoded.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -email
Email address of the contact.
This is mandatory if Id is not provided.

```yaml
Type: String
Parameter Sets: Email
Aliases:

Required: False
Position: Named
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
Position: Named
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
Parameter Sets: Id
Aliases:

Required: False
Position: Named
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
Position: Named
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
Position: Named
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
Position: Named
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

### -segmentId
Filters the contacts by the ID of the segment.
Either \`listId\` or \`segmentId\` can be passed.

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

### -sort
Sorts the results in ascending ("asc") or descending ("desc") order of record creation. 
The default order is "desc".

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

## NOTES

## RELATED LINKS

