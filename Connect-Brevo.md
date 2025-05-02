# Connect-Brevo

## SYNOPSIS
Connects to the Brevo API using the provided API key and URI.

## SYNTAX

```
Connect-Brevo [-APIkey] <PSCredential> [[-APIuri] <String>] [-NoWelcome] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
The \`Connect-Brevo\` function authenticates to the Brevo API using the provided API key and optional API URI. 
It sets the API URI and API key as script-scoped variables and attempts to connect to the Brevo API.

## EXAMPLES

### EXAMPLE 1
```
Connect-Brevo -APIkey (Get-Credential)
```

Connects to the Brevo API using the provided API key and the default API URI.

## PARAMETERS

### -APIkey
The API key to use for authentication.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -APIuri
The complete URI of the Brevo API.
e.g.
https://api.brevo.com/v3/

```yaml
Type: String
Parameter Sets: (All)
Aliases: uri, apiurl

Required: False
Position: 2
Default value: Https://api.brevo.com/v3
Accept pipeline input: False
Accept wildcard characters: False
```

### -NoWelcome
Suppresses the welcome message.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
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

### The function does not accept pipeline input.
## OUTPUTS

### Returns $null if the connection fails, or the account information if the connection is successful.
### If the -NoWelcome switch is used, it returns $true if the connection is successful, otherwise $null.
## NOTES

## RELATED LINKS

