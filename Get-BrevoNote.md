# Get-BrevoNote

## SYNOPSIS
Retrieves notes from Brevo CRM.

## SYNTAX

### List (Default)
```
Get-BrevoNote [-Entity <String>] [-EntityIds <String>] [-DateFrom <Int64>] [-DateTo <Int64>] [-Offset <Int64>]
 [-Limit <Int64>] [-Sort <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ById
```
Get-BrevoNote -Id <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoNote cmdlet retrieves notes from Brevo CRM.
You can retrieve a single note by its ID or list multiple notes with optional filtering and sorting.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoNote -Id "12345"
```

Retrieves a single note with ID 12345.

### EXAMPLE 2
```
Get-BrevoNote -Entity "contacts" -Limit 10
```

Retrieves up to 10 notes associated with contacts.

### EXAMPLE 3
```
Get-BrevoNote -Entity "deals" -DateFrom 1640995200 -DateTo 1641081600 -Sort "desc"
```

Retrieves notes for deals within a specific date range, sorted in descending order.

## PARAMETERS

### -DateFrom
The start date for filtering notes (Unix timestamp).

```yaml
Type: Int64
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -DateTo
The end date for filtering notes (Unix timestamp).

```yaml
Type: Int64
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Entity
The type of entity to filter notes by.
Valid values are "companies", "deals", "contacts".

```yaml
Type: String
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -EntityIds
Comma-separated list of entity IDs to filter notes by.

```yaml
Type: String
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
The ID of the specific note to retrieve.
This parameter is mandatory when using the ById parameter set.

```yaml
Type: String
Parameter Sets: ById
Aliases: NoteId

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
The maximum number of notes to return.
Default is 50.

```yaml
Type: Int64
Parameter Sets: List
Aliases:

Required: False
Position: Named
Default value: 50
Accept pipeline input: False
Accept wildcard characters: False
```

### -Offset
The number of notes to skip for pagination.

```yaml
Type: Int64
Parameter Sets: List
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

### -Sort
The sort order for the results.
Valid values are "asc" or "desc".

```yaml
Type: String
Parameter Sets: List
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

[https://developers.brevo.com/reference/get-a-note](https://developers.brevo.com/reference/get-a-note)

[https://developers.brevo.com/reference/get-all-notes](https://developers.brevo.com/reference/get-all-notes)


