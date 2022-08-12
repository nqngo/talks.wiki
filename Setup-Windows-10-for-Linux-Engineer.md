Windows is now pretty great for Linux Development. This documents the process for setup Windows and using script automation when possible. This article assume this is on a fresh copy of Windows or development laptop.

# Prerequisite

Open a new `Windows PowerShell` terminal in Administrator Mode.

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

# Exit if we are not using Windows 10
if ((Get-WmiObject -class Win32_OperatingSystem).Version -match '^10\.') {
    throw 'ERROR: Not Windows 10.'
}
# Exit if wsl is already installed
try {
    wsl2 -l | Out-Null
}
Catch [System.Management.Automation.CommandNotFoundException] {
    throw 'ERROR: WSL is already installed.'
}
# Install WSL2 if we are on build 19041+
if ((Get-WmiObject -class Win32_OperatingSystem).BuildNumber -gt 19041) {
    ws --install
} else {
    Write-Output "WARNING: Unsupported Windows 10 version. Updating to the latest Windows Service Pack"
    $dir = 'C:\_Windows_FU\packages'
    mkdir $dir
    $webClient = New-Object System.Net.WebClient
    $url = 'https://go.microsoft.com/fwlink/?LinkID=799445'
    $file = "$($dir)\Win10Upgrade.exe"
    $webClient.DownloadFile($url,$file)
    Start-Process -FilePath $file -ArgumentList '/quietinstall /skipeula /auto upgrade /copylogs $dir'
    
    sleep 10
    Remove-Item "C:\_Windows_FU" -Recurse -Force -Confirm:$false
    
    Write-Warning "Windows 10 Service Upgrade Finished! Please restart and rerun this script."
}
```

