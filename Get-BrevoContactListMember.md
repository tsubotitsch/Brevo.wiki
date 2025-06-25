# Get-BrevoContactListMember

## SYNOPSIS
Retrieves members of a specified contact list.

## SYNTAX

```
Get-BrevoContactListMember [-listId] <Int32> [[-modifiedSince] <String>] [[-limit] <Int32>] [[-offset] <Int32>]
 [[-sort] <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoContactListMember function retrieves the members of a contact list based on the provided list ID. 
Optional parameters allow filtering by modification date, limiting the number of results, specifying an offset, 
and sorting the results.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoContactListMember -listId 12345 -modifiedSince "2023-01-01T00:00:00.000Z" -limit 100 -offset 0 -sort "asc"
```

This example retrieves up to 100 members of the contact list with ID 12345, modified after January 1, 2023, 
starting from the first record, sorted in ascending order.

## PARAMETERS

### -limit
Specifies the number of documents per page.
Acceptable values are between 0 and 500.
Defaults to 50 if not provided.
This parameter is optional.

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
The ID of the contact list to retrieve members from.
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

### -modifiedSince
Filters the contacts modified after a given UTC date-time (YYYY-MM-DDTHH:mm:ss.SSSZ). 
It is recommended to pass your timezone in date-time format for accurate results.
This parameter is optional.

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

### -offset
Specifies the index of the first document of the page.
This parameter is optional.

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

### -sort
Sorts the results in ascending or descending order of record creation. 
If not provided, the default order is descending.
This parameter is optional.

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

### Returns the list of contacts retrieved from the specified contact list.
## NOTES
This function uses the Invoke-BrevoCall cmdlet to make the API call to retrieve the contact list members.
Ensure that the Invoke-BrevoCall cmdlet is properly configured and available in your environment.

## RELATED LINKS

