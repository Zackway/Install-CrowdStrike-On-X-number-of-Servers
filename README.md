param(
    [string[]]$Servers = @(
        "SERVER01",
        "SERVER02",
        "SERVER03",
        "SERVER04",
        "SERVER05"
    ),

    [string]$InstallerPath = "C:\Install\WindowsSensor.exe",

    [System.Management.Automation.PSCredential]$Credential
)

# Require exactly five distinct targets to avoid accidentally broad deployment.
if ($Servers.Count -ne 5 -or @($Servers | Select-Object -Unique).Count -ne 5) {
    throw "Provide exactly five distinct server names."
}

if (-not (Test-Path -LiteralPath $InstallerPath -PathType Leaf)) {
    throw "CrowdStrike installer not found: $InstallerPath"
}

# Read the CID from this PC's installed CrowdStrike sensor.
try {
    $CustomerId = (Get-ItemProperty `
        -LiteralPath "HKLM:\SOFTWARE\CrowdStrike\RegistrationInfo" `
        -Name "CustomerID" `
        -ErrorAction Stop).CustomerID
} catch {
    throw "Could not read the CrowdStrike CID from this PC. Confirm the sensor is installed and the CID is available."
}

$CustomerId = [string]$CustomerId
if ([string]::IsNullOrWhiteSpace($CustomerId)) {
    throw "The CID read from this PC was empty. No servers were changed."
}

$results = foreach ($server in $Servers) {
    $session = $null
    $remoteInstaller = "C:\Windows\Temp\WindowsSensor-$([guid]::NewGuid().ToString('N')).exe"

    try {
        $sessionParams = @{
            ComputerName = $server
            ErrorAction  = "Stop"
        }
        if ($Credential) {
            $sessionParams.Credential = $Credential
        }

        $session = New-PSSession @sessionParams

        Copy-Item -LiteralPath $InstallerPath `
            -Destination $remoteInstaller `
            -ToSession $session `
            -ErrorAction Stop

        $exitCode = Invoke-Command -Session $session `
            -ArgumentList $remoteInstaller, $CustomerId `
            -ErrorAction Stop `
            -ScriptBlock {
                param([string]$Path, [string]$Cid)

                try {
                    $process = Start-Process `
                        -FilePath $Path `
                        -ArgumentList @("/install", "/quiet", "/norestart", "CID=$Cid") `
                        -Wait `
                        -PassThru `
                        -ErrorAction Stop

                    $process.ExitCode
                } finally {
                    Remove-Item -LiteralPath $Path -Force -ErrorAction SilentlyContinue
                }
            }

        if ($exitCode -eq 0) {
            [pscustomobject]@{ Server = $server; Result = "Installed"; ExitCode = $exitCode }
        } elseif ($exitCode -eq 3010) {
            [pscustomobject]@{ Server = $server; Result = "Installed; reboot required"; ExitCode = $exitCode }
        } else {
            [pscustomobject]@{ Server = $server; Result = "Installer returned a non-success code"; ExitCode = $exitCode }
        }
    } catch {
        [pscustomobject]@{ Server = $server; Result = $_.Exception.Message; ExitCode = $null }
    } finally {
        if ($session) {
            Remove-PSSession -Session $session -ErrorAction SilentlyContinue
        }
    }
}

$results | Format-Table -AutoSize
