eventid = 4688
AND (
  filePath CONTAINS "w3wp.exe"
  OR filePath CONTAINS "aspnet_wp.exe"
)
AND (
  destinationProcessName CONTAINS "cmd.exe"
  OR destinationProcessName CONTAINS "powershell.exe"
  OR destinationProcessName CONTAINS "pwsh.exe"
  OR destinationProcessName CONTAINS "wscript.exe"
  OR destinationProcessName CONTAINS "cscript.exe"
  OR destinationProcessName CONTAINS "mshta.exe"
  OR destinationProcessName CONTAINS "rundll32.exe"
  OR destinationProcessName CONTAINS "regsvr32.exe"
)
