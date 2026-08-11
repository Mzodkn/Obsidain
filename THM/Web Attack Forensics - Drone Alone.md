# Splunk
## Detect Suspicious Web Commands
`index=windows_apache_error ("cmd.exe" OR "powershell" OR "Internal Server Error")`

`index=windows_sysmon *cmd.exe* *whoami*`

## Identify Base64-Encoded PowerShell Payloads
`index=windows_sysmon Image="*powershell.exe" (CommandLine="*enc*" OR CommandLine="*-EncodedCommand*" OR CommandLine="*Base64*")`