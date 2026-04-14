# Update-BrevoCompany

## SYNOPSIS
Updates an existing company in Brevo CRM.

## SYNTAX

```
Update-BrevoCompany [-Id] <String> [[-Name] <String>] [[-Email] <String>] [[-Phone] <String>]
 [[-Website] <String>] [[-Address] <String>] [[-City] <String>] [[-State] <String>] [[-ZipCode] <String>]
 [[-Country] <String>] [[-Industry] <String>] [[-NumberOfEmployees] <Int32>] [[-Revenue] <Decimal>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Updates the properties of a company identified by its ID.

## EXAMPLES

### EXAMPLE 1
```
Update-BrevoCompany -Id "123456" -Name "Acme Corp Updated" -Phone "+1-555-0200"
```

Updates the name and phone number of a company.

## PARAMETERS

### -Address
The updated address of the company (stored as the 'address' attribute).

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

### -City
The updated city of the company (stored as the 'city' attribute).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Country
The updated country of the company (stored as the 'country' attribute).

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

### -Email
The updated email address of the company (stored as the 'email' attribute).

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

### -Id
The unique ID of the company to update.
This parameter is mandatory.

```yaml
Type: String
Parameter Sets: (All)
Aliases: CompanyId

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Industry
The updated industry of the company (stored as the 'industry' attribute).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The updated name of the company.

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

### -NumberOfEmployees
The updated number of employees (stored as the 'number_of_employees' attribute).

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Phone
The updated phone number of the company (stored as the 'phone_number' attribute).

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

### -Revenue
The updated annual revenue (stored as the 'annual_revenue' attribute).

```yaml
Type: Decimal
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
The updated state/province of the company (stored as the 'state' attribute).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Website
The updated website URL of the company (stored as the 'website' attribute).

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

### -ZipCode
The updated postal code of the company (stored as the 'zip_code' attribute).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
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

[https://developers.brevo.com/reference/update-company](https://developers.brevo.com/reference/update-company)


