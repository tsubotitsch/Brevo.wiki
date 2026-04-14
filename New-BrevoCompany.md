# New-BrevoCompany

## SYNOPSIS
Creates a new company in Brevo CRM.

## SYNTAX

```
New-BrevoCompany [-Name] <String> [[-Email] <String>] [[-Phone] <String>] [[-Website] <String>]
 [[-Address] <String>] [[-City] <String>] [[-State] <String>] [[-ZipCode] <String>] [[-Country] <String>]
 [[-Industry] <String>] [[-NumberOfEmployees] <Int32>] [[-Revenue] <Decimal>] [[-LinkedContactIds] <Int32[]>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The New-BrevoCompany cmdlet creates a new company in Brevo CRM.

## EXAMPLES

### EXAMPLE 1
```
New-BrevoCompany -Name "Acme Corp" -Email "info@acme.com" -Phone "+1-555-0100" -Website "https://acme.com"
```

Creates a new company with basic information.

## PARAMETERS

### -Address
The address of the company (stored as the 'address' attribute).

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

### -City
The city where the company is located (stored as the 'city' attribute).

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

### -Country
The country of the company (stored as the 'country' attribute).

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

### -Email
The email address associated with the company (stored as the 'email' attribute).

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

### -Industry
The industry of the company (stored as the 'industry' attribute).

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

### -LinkedContactIds
An array of contact IDs to link to the company at creation time.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The name of the company.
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

### -NumberOfEmployees
The number of employees in the company (stored as the 'number_of_employees' attribute).

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Phone
The phone number of the company (stored as the 'phone_number' attribute).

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
The annual revenue of the company (stored as the 'annual_revenue' attribute).

```yaml
Type: Decimal
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
The state/province of the company (stored as the 'state' attribute).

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

### -Website
The website URL of the company (stored as the 'website' attribute).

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

### -ZipCode
The postal code of the company (stored as the 'zip_code' attribute).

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://developers.brevo.com/reference/create-company](https://developers.brevo.com/reference/create-company)


