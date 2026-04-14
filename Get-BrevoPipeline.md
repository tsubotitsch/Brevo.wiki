# Get-BrevoPipeline

## SYNOPSIS
Retrieves pipelines from Brevo CRM.

## SYNTAX

```
Get-BrevoPipeline [[-Id] <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoPipeline cmdlet retrieves pipelines and their stages from Brevo CRM. 
You can retrieve a single pipeline by its ID or list all available pipelines.

Note: The list endpoint (GET /crm/pipeline/details) is deprecated.
Use the get by ID endpoint for the most current API behavior.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoPipeline
```

Retrieves all available pipelines.

### EXAMPLE 2
```
Get-BrevoPipeline -Id "pipe123"
```

Retrieves a single pipeline with ID pipe123.

## PARAMETERS

### -Id
The ID of the specific pipeline to retrieve.
If not specified, lists all pipelines.

```yaml
Type: String
Parameter Sets: (All)
Aliases: PipelineId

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

## RELATED LINKS

[https://developers.brevo.com/reference/get-pipeline-details](https://developers.brevo.com/reference/get-pipeline-details)


