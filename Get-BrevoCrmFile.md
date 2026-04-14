# Get-BrevoCrmFile

## SYNOPSIS
Retrieves files from Brevo CRM.

## SYNTAX

### List (Default)
```
Get-BrevoCrmFile [-Limit <Int64>] [-Offset <Int64>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ById
```
Get-BrevoCrmFile -Id <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-BrevoCrmFile cmdlet retrieves files from Brevo CRM.
You can retrieve a single file by its ID or list multiple files with optional pagination.

## EXAMPLES

### EXAMPLE 1
```
Get-BrevoCrmFile -Id "file123"
```

Retrieves a single file with ID file123.

### EXAMPLE 2
```
Get-BrevoCrmFile -Limit 10
```

Retrieves the first 10 files.

## PARAMETERS

### -Id
The ID of the specific file to retrieve.
This parameter is mandatory when using the ById parameter set.

```yaml
Type: String
Parameter Sets: ById
Aliases: FileId

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
The maximum number of files to return.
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
The number of files to skip for pagination.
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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://developers.brevo.com/reference/get-files](https://developers.brevo.com/reference/get-files)

[https://developers.brevo.com/reference/get-a-file](https://developers.brevo.com/reference/get-a-file)


