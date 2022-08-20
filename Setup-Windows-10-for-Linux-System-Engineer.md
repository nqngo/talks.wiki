Windows is now pretty great for Linux Development. This documents the process for setup Windows and using script automation when possible. This article assume this is on a fresh copy of Windows or development laptop.

# Prerequisite

Open a new `Windows PowerShell` terminal in Administrator Mode.

# (Optional) Upgrading to latest Windows Build

If you are running a Windows Build older than 19041, update to the latest Service Pack version.

```ps
# update-windows-10-to-latest-build.ps1

# Exit if we are not using Windows 10
if ((Get-WmiObject -class Win32_OperatingSystem).Version -notmatch '^10\.') {
    Write-Host 'ERROR: Not Windows 10.' -ForegroundColor Red
    Exit 1
}

# Install the update
Write-Output "WARNING: Updating to the latest Windows Service Pack..."
$dir = 'C:\_Windows_FU\packages'
mkdir $dir
$webClient = New-Object System.Net.WebClient
$url = 'https://go.microsoft.com/fwlink/?LinkID=799445'
$file = "$($dir)\Win10Upgrade.exe"
$webClient.DownloadFile($url,$file)
Start-Process -FilePath $file -ArgumentList '/quietinstall /skipeula /auto upgrade /copylogs $dir'
    
# Clean up
sleep 10
Remove-Item "C:\_Windows_FU" -Recurse -Force -Confirm:$false
Write-Host "Windows 10 Service Upgrade Finished! Restarting..." -ForegroundColor Yellow
Restart-Computer -Confirm
```

# (Optional) Trigger Windows Store Updates

Run the following script to trigger `Update All` on `Windows Store`. Unfortunately at this stage, the method is async and do not reported successfully status update.

```ps1
# update-windows-store-apps.ps1
Get-CimInstance -Namespace "Root\cimv2\mdm\dmmap" -ClassName "MDM_EnterpriseModernAppManagement_AppManagement01" | 
    Invoke-CimMethod -MethodName UpdateScanMethod
```

# Setup WSL2

> The Windows Subsystem for Linux lets developers run a GNU/Linux environment -- including most command-line tools, utilities, and applications -- directly on Windows, unmodified, without the overhead of a traditional virtual machine or dualboot setup.

Microsoft documented the process for installing WSL here: https://docs.microsoft.com/en-us/windows/wsl/install

On your Powershell console, run:
```ps
wsl --install
```

> [!WARNING]
> You must be running Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11. If your windows version is lower, run cumulative update for Windows to get the latest Service Pack.

Alternatively, you can automate this process by:

```ps
# w10-wsl-install.ps1

# Exit if wsl is already installed
try {
    wsl -l | Out-Null
}
Catch [System.Management.Automation.CommandNotFoundException] {
    Write-Host 'ERROR: WSL already installed.' -ForegroundColor Red
    Exit 1
}
# Install WSL2 if we are on build 19041+
if ((Get-WmiObject -class Win32_OperatingSystem).BuildNumber -gt 19041) {
    ws --install
} else {
    Write-Output "WARNING: Unsupported Windows 10 version. Updating to the latest Windows Service Pack"
}
```

# Install packages via PowerShell

At the time of writing, I would recommend using [Chocolatey](https://chocolatey.org/) over Windows built-in [Winget](https://docs.microsoft.com/en-us/windows/package-manager/winget/) as Chocolatey has significant more packages support than Winget.

To start, install Chocolatey:

```ps
# install-chocolatey.ps1
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

Install packages:
```ps
# install-dev-packages.sh
choco feature enable -n=allowGlobalConfirmation

# Utilities 
choco install dotnet-runtime
choco install 7zip
choco install powertoys
choco install greenshot
choco install microsoft-windows-terminal # Update WindowsStore if error

# Fonts
choco install nerd-fonts-droidsansmono --pre

# Hashicorp
choco install terraform
choco install packer

# (Optional) Otherwise, use minikube inside WSL2
choco install minikube
choco install kubernetes-helm

# CLI tools
choco install git
choco install gnupg
choco install gsudo
choco install gh

# IDE
choco install vscode
```

Once `gsudo` is installed. We can dropped out of privileged shell and only escalated once needed.

# (Optional) Use DroidSans Mono Nerd Fonts in Windows Terminal

To install the Nerd Fonts we fetched through Chocolatey, run the following in an unprivileged Powershell:

```ps
# set-font-windows-terminal.ps1

$fontFace = "DroidSansMono Nerd Font"
$fontSize = 11
$settingsJsonPath = "$($env:LOCALAPPDATA)\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json"

$fontProperties = @{
    face=$fontFace;
    size=$fontSize
}

$settings = Get-Content $settingsJsonPath -Raw | ConvertFrom-Json
ForEach ($profile in $settings.profiles.list) {
    $font = [PSCustomObject]$fontProperties
    $profile | Add-Member -NotePropertyName font -NotePropertyValue $font -Force

    $profile.font = $font
}

$settings | ConvertTo-Json -depth 100 | Out-File $settingsJsonPath

Write-Host "SUCCESS: Setting all Windows Terminal profile font to $fontFace ($fontSize)" -ForegroundColor Green
```ps
# install-vscode-extensions.ps1

# Hashicorp
code --install-extension 4ops.packer
code --install-extension hashicorp.terraform
code --install-extension infracost.infracost

# Scripting
code --install-extension github.copilot
code --install-extension ms-vscode.powershell

# Kubernetes
code --install-extension Tim-Koehler.helm-intellisense
code --install-extension ms-kubernetes-tools.vscode-kubernetes-tools
```

# Configure GPG for Windows and WSL2

`gnupg` is a must if you are looking into signing code commits and storing password through [pass](https://www.passwordstore.org/) in WSL2. It also allows us to use Yubikey as the ssh-agent to securely login via hardware security token. I used [win-gpg-agent](https://github.com/rupor-github/win-gpg-agent) to provide GPG relay to WSL2 from Windows.

> [NOTE!] While `gnupg` installed via `Chocolatey` should work out of the box, I found that its Qt-based `pinentry` can be buggy and might not pass the PIN through. `win-gpg-agent` `pinentry` program works better from my experience.

```ps
# install-win-gpg-agent.ps1

Push-Location -Path $env:USERPROFILE  # Or, wherever you want the win-gpg-agent directory located 
$uriLatestWinGpgAgentZip = Invoke-RestMethod -Uri "https://api.github.com/repos/rupor-github/win-gpg-agent/releases/latest"  | Select-Object -Property assets -ExpandProperty assets |  Where-Object -FilterScript {$_.name -eq "win-gpg-agent.zip" } | Select-Object -Property browser_download_url -ExpandProperty browser_download_url 
Invoke-WebRequest  -OutFile "win-gpg-agent.zip" -Uri $uriLatestWinGpgAgentZip
Expand-Archive .\win-gpg-agent.zip
Remove-Item .\win-gpg-agent.zip
Pop-Location
```

`win-gpg-agent` will then needed to be configured as followed:

```ps
# configure-win-gpg-agent.ps1

$agentPath="$env:USERPROFILE\win-gpg-agent\agent-gui.exe"

# Configure startup
gsudo Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "GPG Agent" -Value $agentPath

# Stop the native ssh-agent service, gpg-agent will take over
gsudo Stop-Service ssh-agent
gsudo Set-Service -StartupType Disabled ssh-agent
```

