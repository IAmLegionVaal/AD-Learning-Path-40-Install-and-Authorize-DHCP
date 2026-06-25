# AD Learning Path 40 — Install and Authorize DHCP

## Objective
Install the DHCP Server role on `SRV01`, authorize it in Active Directory, and verify the service before creating any scope.

## Prerequisites
- Domain-joined `SRV01` with static `10.10.10.20`
- Healthy AD and DNS
- No competing DHCP service on the isolated lab switch
- Authorized account for DHCP registration in AD

## Setup
1. Install the DHCP role and management tools.
2. Create the DHCP local security groups.
3. Restart the DHCP service.
4. Authorize `SRV01.corp.lab` with address `10.10.10.20` in AD.
5. Verify the authorization list and operational log.
6. Do not create an active scope until Activity 41.

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
netsh.exe dhcp add securitygroups
Restart-Service DHCPServer
Add-DhcpServerInDC -DnsName 'SRV01.corp.lab' -IPAddress '10.10.10.20'
```

## Validation
```powershell
Get-WindowsFeature DHCP
Get-DhcpServerInDC
Get-Service DHCPServer
Get-DhcpServerSetting -ComputerName SRV01
Get-DhcpServerv4Scope -ComputerName SRV01
Get-WinEvent -LogName 'Microsoft-Windows-DHCP-Server/Operational' -MaxEvents 50
```

Expected state: the role and tools are installed, the service is running, the server is authorized, and no client scope is active yet.

## Evidence
Store role-installation output, AD authorization list, service state, operational events, proof that no active scope exists, troubleshooting, and final result under `evidence/`.

## Troubleshooting
- Service stops or refuses leases: confirm AD authorization.
- Duplicate or stale authorization: inspect the authorization list and remove only a verified stale entry.
- Tools are missing: reinstall the role with management tools.

## Security notes
An unauthorized DHCP server can redirect DNS and gateway settings. Keep this role on the isolated lab network and restrict DHCP administrators.

## Cleanup
Remove the AD authorization before uninstalling the DHCP role.

## References
- Microsoft Learn: Install and configure DHCP Server
- Microsoft Learn: DHCP authorization

## Next activity
`AD-Learning-Path-41-Create-a-DHCP-Scope-and-Options`
