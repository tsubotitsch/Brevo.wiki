# Update-BrevoTask

## SYNOPSIS
Updates an existing task in Brevo CRM.

## SYNTAX

```
Update-BrevoTask [-Id] <String> [[-Name] <String>] [[-Description] <String>] [[-DueDate] <DateTime>]
 [[-Priority] <String>] [[-Status] <String>] [[-AssignedToId] <Int32>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
Updates the properties of a task identified by its ID.

## EXAMPLES

### EXAMPLE 1
```
Update-BrevoTask -Id "task123" -Name "Updated Task" -Status "Completed"
```

Updates the name and status of a task.

## PARAMETERS

### -AssignedToId
The updated user ID for task assignment.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Description
The updated description of the task.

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

### -DueDate
The updated due date of the task.
Accepts any value parseable as a DateTime; sent to the API as ISO 8601.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
The unique ID of the task to update.
This parameter is mandatory.

```yaml
Type: String
Parameter Sets: (All)
Aliases: TaskId

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The updated name of the task.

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

### -Priority
The updated priority.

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

### -Status
The updated status.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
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

[https://developers.brevo.com/reference/update-a-task](https://developers.brevo.com/reference/update-a-task)


