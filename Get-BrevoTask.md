# Get-BrevoTask

## SYNOPSIS
Retrieves tasks from Brevo CRM.

## SYNTAX

### List (Default)
```
Get-BrevoTask [-Limit <Int64>] [-Offset <Int64>] [-Sort <String>] [-SortBy <String>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ById
```
Get-BrevoTask -Id <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoTask cmdlet retrieves tasks from Brevo CRM.
You can retrieve a single task by its ID or list multiple tasks with optional filtering and pagination.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoTask -Id "task123"
```

Retrieves a single task with ID task123.

### EXAMPLE 2
```
Get-BrevoTask -Limit 10
```

Retrieves the first 10 tasks.

## PARAMETERS

### -Id
The ID of the specific task to retrieve.
This parameter is mandatory when using the ById parameter set.

```yaml
Type: String
Parameter Sets: ById
Aliases: TaskId

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
The maximum number of tasks to return.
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
The number of tasks to skip for pagination.
Default is 0.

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

### -SortBy
The field to sort by.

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

[https://developers.brevo.com/reference/get-tasks](https://developers.brevo.com/reference/get-tasks)

[https://developers.brevo.com/reference/get-a-task](https://developers.brevo.com/reference/get-a-task)


