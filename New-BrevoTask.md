# New-BrevoTask

## SYNOPSIS
Creates a new task in Brevo CRM.

## SYNTAX

```
New-BrevoTask [-Name] <String> [[-Description] <String>] [[-DueDate] <DateTime>] [[-Priority] <String>]
 [[-Status] <String>] [[-AssignedToId] <Int32>] [[-LinkedContactIds] <Int32[]>] [[-LinkedDealIds] <String[]>]
 [[-LinkedCompanyIds] <String[]>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The New-BrevoTask cmdlet creates a new task in Brevo CRM.

## EXAMPLES

### EXAMPLE 1
```
New-BrevoTask -Name "Follow up call" -DueDate "2024-12-31" -Priority "High"
```

Creates a new task with a due date and priority.

## PARAMETERS

### -AssignedToId
The user ID of the person this task is assigned to.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Description
The description of the task.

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

### -DueDate
The due date for the task.
Accepts any value parseable as a DateTime; sent to the API as ISO 8601.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkedCompanyIds
An array of company IDs to link to the task.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkedContactIds
An array of contact IDs to link to the task.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkedDealIds
An array of deal IDs to link to the task.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The name of the task.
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

### -Priority
The priority of the task.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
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
The current status of the task.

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

## RELATED LINKS

[https://developers.brevo.com/reference/create-a-task](https://developers.brevo.com/reference/create-a-task)


