# New-BrevoCrmFile

## SYNOPSIS
Uploads a new file to Brevo CRM.

## SYNTAX

```
New-BrevoCrmFile [-FilePath] <String> [[-LinkedDealIds] <String[]>] [[-LinkedContactIds] <Int32[]>]
 [[-LinkedCompanyIds] <String[]>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The New-BrevoCrmFile cmdlet uploads a new file to Brevo CRM using multipart form data.

## EXAMPLES

### EXAMPLE 1
```
New-BrevoCrmFile -FilePath "C:\documents\contract.pdf"
```

Uploads a PDF file to Brevo CRM.

### EXAMPLE 2
```
New-BrevoCrmFile -FilePath "C:\documents\contract.pdf" -LinkedDealIds @("deal1")
```

Uploads a file and links it to a specific deal.

## PARAMETERS

### -FilePath
The local path to the file to upload.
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

### -LinkedCompanyIds
An array of company IDs to link to the file.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkedContactIds
An array of contact IDs to link to the file.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LinkedDealIds
An array of deal IDs to link to the file.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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

[https://developers.brevo.com/reference/upload-a-file](https://developers.brevo.com/reference/upload-a-file)


