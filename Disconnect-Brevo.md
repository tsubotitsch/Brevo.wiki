---
Category: Commands
external help file: Brevo-help.xml
Module Name: Brevo
online version:
schema: 2.0.0
Type: Command
---

# Disconnect-Brevo

## SYNOPSIS
Disconnects from the Brevo API by clearing the stored API URI and API key.

## SYNTAX

```
Disconnect-Brevo [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The \`Disconnect-Brevo\` function clears the global variables \`$script:APIuri\` and \`$script:APIkey\`, effectively disconnecting from the Brevo API. 
It also provides a confirmation message indicating the disconnection.

## EXAMPLES

### EXAMPLE 1
```
Disconnect-Brevo
```

This command disconnects the current session from the Brevo API and displays a confirmation message.

## PARAMETERS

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
