Select-String -Path "$env:USERPROFILE\qa1-netlog.json" -Pattern 'net_error' | Select-Object -Last 15 | ForEach-Object { $_.Line.Substring(0, [Math]::Min(250, $_.Line.Length)) }
