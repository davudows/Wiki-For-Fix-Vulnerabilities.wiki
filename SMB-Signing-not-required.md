Registry Key:REG ADD "HKLM\System\CurrentControlSet\Services\LanManServer\Parameters" /f /v "requiresecuritysignature"  /t REG_DWORD /d 0x1
Powershell: set-SmbServerConfiguration -RequireSecuritySignature $TRUE -force
Verify:Get-SmbServerConfiguration | select RequireSecuritySignature
