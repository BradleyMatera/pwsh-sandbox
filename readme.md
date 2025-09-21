# PowerShell Offensive Lab on macOS

This guide describes how to build a repeatable PowerShell-based offensive
security lab on macOS using Docker Desktop. The lab provisions an attacker
container that runs PowerShell 7 and two vulnerable targets (Metasploitable 2
and Damn Vulnerable Web Application) on an isolated Docker network so that you
can iterate on collection scripts without touching production systems.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Prepare the Sandbox](#prepare-the-sandbox)
- [Launch the Lab](#launch-the-lab)
- [Run the PowerShell Payloads](#run-the-powershell-payloads)
- [Work with the Targets](#work-with-the-targets)
- [Optional: Extend with Vulhub](#optional-extend-with-vulhub)
- [Clean Up](#clean-up)
- [Troubleshooting](#troubleshooting)
- [Security and Legal Notice](#security-and-legal-notice)
- [Next Steps](#next-steps)

## Overview

The workflow keeps every lab artifact under `~/pwsh-sandbox` and mounts that
directory into the attacker container. You edit scripts on the host using your
normal IDE, then execute them inside the container without rebuilding images.
These instructions target macOS Ventura 13 or newer on both Intel and Apple
Silicon hardware.

## Architecture

The lab runs three containers on a dedicated Docker bridge network.

```text
macOS host
└─ Docker Desktop
   ├─ ps-attacker (Ubuntu 22.04 + PowerShell 7.4, mounts ~/pwsh-sandbox)
   ├─ metasploitable-target (Ubuntu 8.04 vulnerable services)
   └─ dvwa-target (DVWA over Apache/MySQL)
```

All lab containers attach to the `pwsh-lab` network. The ps-attacker container
reaches the targets over that bridge. DVWA additionally publishes
`http://localhost:8080` for browser testing.

## Prerequisites

- macOS 13 or newer with virtualization enabled
- Docker Desktop for Mac 4.27 or newer
- Homebrew for CLI package management
- PowerShell 7.4+ (`pwsh`) installed locally
- Reliable internet connectivity for image pulls and API calls
- At least 8 GB RAM (16 GB recommended when adding Vulhub targets)

### Install Required Tooling

1. Install Homebrew (skip if it already exists):

   ```bash
   /bin/bash -c "$(curl -fsSL \
     https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. Install Docker Desktop and PowerShell:

   ```bash
   brew install --cask docker
   brew install --cask powershell
   ```

3. Launch Docker Desktop so the engine starts, then verify Docker and
   PowerShell:

   ```bash
   docker version
   pwsh --version
   ```

## Prepare the Sandbox

1. Define the lab root and create directories:

   ```bash
   export LAB_ROOT="$HOME/pwsh-sandbox"
   mkdir -p "$LAB_ROOT/scripts" "$LAB_ROOT/data"
   cd "$LAB_ROOT"
   ```

2. Add the PowerShell scripts you want to exercise. The examples below show a
   production-ready geolocation script and a Wi-Fi credential helper that
   adapts to the host OS.

   **`scripts/Get-GeoLocation.ps1`**

   ```powershell
   function Get-GeoLocation {
       [CmdletBinding()]
       param(
           [Parameter(Mandatory=$false)]
           [ValidateNotNullOrEmpty()]
           [string]$IpAddress = ""
       )

       $baseUri = "http://ip-api.com/json/"
       $uri = if ($IpAddress) { "$baseUri$IpAddress" } else { $baseUri }

       try {
           $response = Invoke-RestMethod -Uri $uri -TimeoutSec 10
           if ($response.status -ne "success") {
               throw "Lookup failed: $($response.message)"
           }

           [PSCustomObject]@{
               IpAddress = if ($IpAddress) {
                   $IpAddress
               }
               else {
                   $response.query
               }
               Latitude  = $response.lat
               Longitude = $response.lon
               City      = $response.city
               Region    = $response.regionName
               Country   = $response.country
               Provider  = $response.isp
               Source    = "ip-api.com"
           }
       }
       catch {
           throw "Unable to resolve geolocation for '$IpAddress'. $($_.Exception.Message)"
       }
   }
   ```

   **`scripts/Get-WifiCredentials.ps1`**

   ```powershell
   function Get-WifiCredentials {
       [CmdletBinding()]
       param(
           [Parameter()]
           [string]$FixturePath = "/pwsh-sandbox/data/wifi-fixture.json"
       )

       if ($IsWindows) {
           $profiles = (netsh wlan show profiles) |
               Select-String -Pattern 'All User Profile\s*:\s*(.+)' |
               ForEach-Object { $_.Matches[0].Groups[1].Value.Trim() }

           foreach ($profile in $profiles) {
               $details = netsh wlan show profile name="$profile" key=clear
               $keyMatch = $details | Select-String -Pattern 'Key Content\s*:\s*(.+)'
               [PSCustomObject]@{
                   ProfileName = $profile
                   Password    = if ($keyMatch) {
                       $keyMatch.Matches[0].Groups[1].Value.Trim()
                   }
                   else {
                       $null
                   }
               }
           }
       }
       elseif ($IsLinux -or $IsMacOS) {
           if (-not (Test-Path -Path $FixturePath)) {
               throw "Capture Wi-Fi credentials on Windows and copy them to $FixturePath."
           }
           Get-Content -Path $FixturePath | ConvertFrom-Json
       }
       else {
           $platform = [System.Environment]::OSVersion.Platform
           throw "Unsupported platform: $platform"
       }
   }
   ```

   *Optional (run on Windows):* Export live Wi-Fi credentials to JSON for use
   inside the lab.

   **`scripts/Export-WifiCredentials.Windows.ps1`**

   ```powershell
   [CmdletBinding()]
   param(
       [Parameter()]
       [string]$OutFile = "$env:USERPROFILE\\wifi-credentials.json"
   )

   Write-Verbose "Exporting Wi-Fi credentials to $OutFile"
   $creds = Get-WifiCredentials
   $creds | ConvertTo-Json -Depth 3 | Set-Content -Path $OutFile -Encoding UTF8
   $count = ($creds | Measure-Object).Count
   Write-Host "Saved $count profile(s) to $OutFile"
   ```

   Copy the exported JSON into `$LAB_ROOT/data/wifi-fixture.json` before running
   the lab if you need sample data inside the container.

## Launch the Lab

Run the following commands from `~/pwsh-sandbox` (the lab root) unless noted.

1. Pull the required container images. Apple Silicon users should request AMD64
   layers for Metasploitable and the PowerShell image:

   ```bash
   docker pull --platform linux/amd64 \
     mcr.microsoft.com/powershell:7.4-ubuntu-22.04
   docker pull --platform linux/amd64 tleemcjr/metasploitable2
   docker pull vulnerables/web-dvwa
   ```

2. Create a dedicated Docker network (idempotent):

   ```bash
   docker network inspect pwsh-lab >/dev/null 2>&1 || \
     docker network create pwsh-lab
   ```

3. Start the attacker container and mount the sandbox directory:

   ```bash
   docker run -d \
     --name ps-attacker \
     --hostname ps-attacker \
     --network pwsh-lab \
     --restart unless-stopped \
     --volume "$LAB_ROOT":/pwsh-sandbox \
     mcr.microsoft.com/powershell:7.4-ubuntu-22.04 \
     sleep infinity
   ```

4. Start the Metasploitable 2 target:

   ```bash
   docker run -d \
     --name metasploitable-target \
     --hostname metasploitable \
     --network pwsh-lab \
     --restart unless-stopped \
     tleemcjr/metasploitable2
   ```

   The container exposes many services internally. Map ports to the host only
   when you have a specific use case, for example `-p 8022:22` for SSH.

5. Start DVWA and publish it to the host for browser access:

   ```bash
   docker run -d \
     --name dvwa-target \
     --hostname dvwa \
     --network pwsh-lab \
     --restart unless-stopped \
     -p 8080:80 \
     vulnerables/web-dvwa
   ```

6. Confirm that all containers are healthy:

   ```bash
   docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
   ```

## Run the PowerShell Payloads

1. Open an interactive PowerShell session inside the attacker container:

   ```bash
   docker exec -it ps-attacker pwsh
   ```

2. Import and run the scripts:

   ```powershell
   Set-Location /pwsh-sandbox/scripts
   . ./Get-GeoLocation.ps1
   . ./Get-WifiCredentials.ps1

   $geo = Get-GeoLocation
   $geo | Format-List

   $wifi = Get-WifiCredentials -FixturePath /pwsh-sandbox/data/wifi-fixture.json
   $wifi | Format-Table -AutoSize
   ```

   Sample output:

   ```text
   IpAddress : 203.0.113.8
   Latitude  : 37.7749
   Longitude : -122.4194
   City      : San Francisco
   Region    : California
   Country   : United States
   Provider  : Example ISP
   Source    : ip-api.com

   ProfileName Password
   ----------- --------
   OfficeWiFi  SuperSecret123!
   GuestWifi   (null)
   ```

3. Exit the container when you are finished:

   ```powershell
   exit
   ```

## Work with the Targets

### Metasploitable 2

- Discover the container IP:

  ```bash
  docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
    metasploitable-target
  ```

- Verify connectivity from the attacker container (replace the IP as needed):

  ```bash
  docker exec -it ps-attacker pwsh -Command \
    "Test-NetConnection -ComputerName 172.18.0.10 -Port 80"
  ```

- Issue HTTP requests, enumerate services, or launch Metasploit modules. The
  default credentials for many services are `msfadmin:msfadmin`.

### DVWA

- Access the web UI at `http://localhost:8080` (credentials `admin` /
  `password`).
- On first login, browse to `Setup / Create / Reset Database` to initialize the
  schema.
- Adjust the DVWA security level to control input sanitization before running
  exploitation scripts.
- From the attacker container you can make scripted requests:

  ```bash
  docker exec -it ps-attacker pwsh -Command \
    "Invoke-WebRequest -Uri http://dvwa/setup.php"
  ```

## Optional: Extend with Vulhub

Add specific CVE playgrounds alongside the base lab:

```bash
git clone https://github.com/vulhub/vulhub.git "$LAB_ROOT/vulhub"
cd "$LAB_ROOT/vulhub/apache/struts2/s2-045"
docker compose up -d
```

The new containers join Docker's default network. Attach them to `pwsh-lab` with
`docker network connect pwsh-lab <container>` or reach them via their bridged IPs
from the attacker container.

## Clean Up

```bash
docker stop ps-attacker metasploitable-target dvwa-target
docker rm ps-attacker metasploitable-target dvwa-target
# Optional: remove Vulhub stacks
# docker compose down --remove-orphans
# Optional: prune images when you are finished
# docker rmi mcr.microsoft.com/powershell:7.4-ubuntu-22.04 \
#   tleemcjr/metasploitable2 vulnerables/web-dvwa
```

Remove the dedicated network when the lab is no longer needed:

```bash
docker network rm pwsh-lab
```

## Troubleshooting

- **Docker reports a platform mismatch:** Pass `--platform linux/amd64` when
  pulling or running PowerShell and Metasploitable images on Apple Silicon.
- **Port already allocated:** Choose non-default host ports or stop the process
  that is holding the port.
- **`Get-WifiCredentials` fails on Linux or macOS:** Export credentials from a
  privileged Windows host and copy the JSON into `data/wifi-fixture.json`.
- **Cannot reach DVWA:** Ensure Docker Desktop is running and that port 8080 is
  free. Use `docker logs dvwa-target` to inspect errors.
- **Containers exit immediately:** Verify that virtualization is enabled and
  install Rosetta 2 on Apple Silicon (`softwareupdate --install-rosetta`).

## Security and Legal Notice

Operate this lab only on equipment you own or are explicitly authorized to
test. The supplied targets are intentionally vulnerable and must never be
exposed to untrusted networks. Review and comply with the terms of any third
party service (such as ip-api.com) before integrating it into automation.

## Next Steps

- Add more PowerShell tooling for network scanning, credential dumping, and
  persistence simulations.
- Mirror real-world infrastructure by adding Vulhub stacks that represent
  specific CVEs.
- Capture metrics by forwarding container logs to ELK or Splunk for blue team
  detections.
- Consider scripting the lab lifecycle with Docker Compose for single-command
  start and stop flows.
