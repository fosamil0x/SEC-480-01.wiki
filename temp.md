param(
    [string]$VmName,
    [string]$SnapshotName,
    [string]$EsxiHost,
    [string]$DatastoreName,
    [string]$NewVmName,
    [ValidateSet("Full","Linked")]
    [string]$CloneType
)

# Prompt for anything not supplied
if (-not $VmName)       { $VmName       = Read-Host "Enter source VM name (e.g. 480-device-firstname)" }
if (-not $SnapshotName) { $SnapshotName = Read-Host "Enter snapshot name (e.g. base)" }
if (-not $EsxiHost)     { $EsxiHost     = Read-Host "Enter ESXi host/IP" }
if (-not $DatastoreName){ $DatastoreName= Read-Host "Enter datastore name" }
if (-not $NewVmName)    { $NewVmName    = Read-Host "Enter new VM name (e.g. Win10.base)" }
if (-not $CloneType)    { $CloneType    = Read-Host "Clone type? Enter Full or Linked" }

# Normalize input a bit
$CloneType = $CloneType.Trim()

# Get base objects
$vm       = Get-VM -Name $VmName
$snapshot = Get-Snapshot -VM $vm -Name $SnapshotName
$vmhost   = Get-VMHost -Name $EsxiHost
$ds       = Get-Datastore -Name $DatastoreName

if ($CloneType -eq "Linked") {
    Write-Host "Creating LINKED clone '$NewVmName' from '$VmName'..."
    $newvm = New-VM -LinkedClone `
                    -Name $NewVmName `
                    -VM $vm `
                    -ReferenceSnapshot $snapshot `
                    -VMHost $vmhost `
                    -Datastore $ds

    # Optional snapshot of the linked clone
    $newvm | New-Snapshot -Name "base"

}
elseif ($CloneType -eq "Full") {
    Write-Host "Creating FULL clone '$NewVmName' from '$VmName'..."

    # Approach: create linked clone temporarily, then full clone from that
    $tempName = "{0}.linked-temp" -f $VmName

    $linkedvm = New-VM -LinkedClone `
                       -Name $tempName `
                       -VM $vm `
                       -ReferenceSnapshot $snapshot `
                       -VMHost $vmhost `
                       -Datastore $ds

    # Now create a full clone from the temporary linked clone
    $newvm = New-VM -Name $NewVmName `
                    -VM $linkedvm `
                    -VMHost $vmhost `
                    -Datastore $ds

    # Optional snapshot of the new full clone
    $newvm | New-Snapshot -Name "base"

    # Clean up the temporary linked clone
    $linkedvm | Remove-VM -Confirm:$false
}
else {
    Write-Error "CloneType must be 'Full' or 'Linked'."
}
