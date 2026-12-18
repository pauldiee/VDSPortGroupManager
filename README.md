# VDSPortGroupManager

A PowerShell utility to export, import, or delete vSphere Distributed Switch (VDS) port groups interactively — useful for backing up port groups before changes, migrating them between switches or vCenters, and cleaning up with proper safeguards.

| Script | Version | Purpose |
|---|---|---|
| `Invoke-VDSPortGroupManager.ps1` | 1.9.0 | Export / import / delete VDS port groups, also onto a switch with other uplink names — lab-tested on vCenter 9.1.1 and 9.0.2, and from vCenter 8.0 U3 to 9.1.1 (vSphere 7 not tested, out of scope) |
| `tests/New-VPGMUplinkTestSet.ps1` | 1.1.0 | Builds, shows and removes a throwaway test set in a **lab** vCenter |
| `tests/New-VPGMScaleSet.ps1` | 0.1.0 | Builds and removes a large port group set (default 1500 over 3 switches) in a **lab** vCenter |

---

## Step-by-step guide

VDSPortGroupManager carries the VDS port groups over in a side-by-side migration to VCF 9. The guide on docs.hollebollevsan.nl walks through it, with the commands and a check per step:

- [Carrying over the networks and the firewall, step 2: VDS port groups](https://docs.hollebollevsan.nl/docs/31-carry-over-networks-and-firewall/#step-2-vds-port-groups): decide where the port groups land, compare the uplink names of the source and target switches, export, import with an uplink map, and undo.
- [Side-by-side migration: build new, then move the workloads](https://docs.hollebollevsan.nl/docs/29-side-by-side-migration/#toolkits): the whole route, and how this toolkit fits with the others.

---

## How it works

The script connects to a vCenter, then runs one of three modes. Pass `-Mode Export|Import|Delete`, or omit it to pick from a menu. Every picker supports single numbers, comma-separated lists, ranges (`2-6`), combinations (`1,3-5,8`), `all`, and `cancel` (`exit`, `quit` and `q` work too). Long lists: filter by name with a wildcard (`*prod*`) or `/text` for a substring; the list is renumbered and `all` takes what the filter shows (`reset` clears it). Above 50 items the picker shows the count and a few examples instead of the whole list (`list` shows everything); above 20 selected items the confirmation shows the count and the first and last 5. To skip the port group picker, pass `-PortGroupName` (Export, Delete) or `-BackupName` (Import) with names or wildcards; to skip the switch menu, pass `-VDSwitchName`. With all three (and a saved credential) an Export or Import runs unattended. In an interactive run without `-BackupDirectory`, the script asks for the backup directory right after the mode: Enter keeps `Backups\` next to the script, `B` opens the Windows folder browser, or type a path (Import shows how many backups the folder holds). Without console input, every prompt stops the script with a message naming the parameters to pass. Every action is logged to the console and a timestamped log file. Long steps show a progress bar with "n of N: item", the percentage and the time left; it disappears when the step ends. Export and import also write a text progress line every 5%, for example `Import [########------------] 24 of 59 (40%), about 01:46 left`, so the progress shows in every console and in the log file.

### Filtering a picker

The filter works in the port group picker. While a filter is on, the prompt shows it, for example `Your selection (filter: /prod, 3 shown)`.

| To | Type |
|---|---|
| Narrow the list | A wildcard (`*prod*`) or `/text` for a substring |
| Change the filter | The new filter straight away; it searches the full list again, not within the previous filter |
| Clear the filter | `reset`, or just Enter |
| See everything in the current list | `list` |

The list is renumbered after every filter and after clearing it, so pick the number from the list shown just above the prompt. `all` takes what the filter shows. A filter that matches nothing leaves the list as it was.

### Export

1. Pick the source VDS.
2. Pick one or more port groups. Each entry shows its VLAN configuration and port count; uplink port groups are excluded.
3. Each selected port group is exported to a portable zip (`<portgroup>.zip`) in the backup directory using the native `Export-VDPortGroup` backup format.
4. Next to each zip, a **settings file** `<portgroup>.json` is written: the port group's complete configuration as the vSphere API returns it (`DVPortgroupConfigInfo`: VLAN, teaming, security, traffic shaping, NetFlow, blocking, filtering, override and reset settings, allocation, NIOC pool, description), with a readable `Summary` on top. Import uses it when the zip alone can't do the job (see below).

> **NSX note:** port groups backed by NSX segments (created by NSX, vSphere with Tanzu / VKS, or VPCs — e.g. `pod-default-*`, `kubernetes-cluster-*`) **cannot be exported** — the vCenter backup API does not support them and their configuration lives in NSX Manager. The picker tags them `[NSX-backed]` and the export skips them with a clear message instead of failing. The summary reports `succeeded / skipped (NSX-backed) / failed`.

### Import

1. Pick one or more zips from the backup directory.
2. Pick the target VDS — or choose **`<Create a NEW VDS and import into it>`**, which prompts for:
   - the datacenter (auto-selected when the vCenter has only one),
   - a name (must not exist yet),
   - the settings: either **clone version, uplink count, uplink port names, and MTU from an existing VDS**, or enter them manually (blank = vCenter defaults).
3. The script checks the chosen names against **all** port groups in the datacenter — vCenter requires distributed port group names to be unique per datacenter, across all switches, so restoring into the same datacenter needs a rename. If clashes are found and no `-NamePrefix` / `-NameSuffix` was given, it prompts for a prefix/suffix interactively.
4. Each zip is imported with `New-VDPortgroup -BackupPath`. Anything still clashing is skipped (with the owning switch named in the message), not failed.
5. **Private VLAN port groups** are rebuilt from the settings file instead (#25): PowerCLI can't read a backup of a PVLAN port group (*"Value cannot be null. (Parameter 'array')"* while reading the zip, on any switch; PowerCLI 13.5.1). The target switch must have that private VLAN in its map (Configure, Private VLAN); if it doesn't, the port group is skipped with a message saying which ID to add.

A freshly created VDS has **no hosts attached**; add hosts before workloads can use the imported port groups.

### Other uplink names on the target switch

An exported port group's teaming policy names its uplinks (`Uplink 1`, `uplink1`, `lag1`, ...). Restoring the zip onto a switch with other names fails in vCenter with `activeUplinkPortName ... is not valid`. That's the usual case in a migration: an older source switch with `Uplink 1` / `Uplink 2`, a VCF-built target switch with `uplink1` / `uplink2`.

Before each import, the script compares the uplink names the port group uses with the target switch's (a port group whose uplink order is inherited from its switch has none of its own and needs no check):

- **All names exist:** the zip is restored as before.
- **Names are missing:** they're reported **before** anything is created, and the port group is rebuilt from its settings file with the names mapped, in one `CreateDVPortgroup` call (all or nothing). The mapping comes from `-UplinkMap`, or from a prompt per missing name with a *skip* option:

  ```powershell
  .\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc02.vcf.lab -Mode Import -UplinkMap @{ 'Uplink 1' = 'uplink1'; 'Uplink 2' = 'uplink2' }
  ```

  Uplinks that are unused in the source port group need no mapping. A LACP LAG mapped to a plain uplink gets a warning to check the load-balancing policy. A NIOC network resource pool the target switch doesn't have falls back to the default, with a warning; so does a VM vNIC network resource pool, which is left out. A source value of `-1` means "no VM vNIC pool" and is simply not sent. Before 1.6.1 leaving it out sent an empty key, and vCenter refused the port group with `invalidVmVnicResourcePoolKey` (seen on a live import, #20).

**Restoring a zip from a newer vCenter onto an older one fails** (*"Uncompress and Deserialize failed on backup config blob"*, lab-verified 9.1.1 → 9.0.2). When that happens and a settings file exists, the script rebuilds the port group from it instead.

What a rebuild carries was checked in the lab by exporting the result again and comparing the complete configuration field by field with the source: identical on all 141 to 147 fields, inherited flags included, for VLAN, trunk, ephemeral binding, explicit failover order, traffic shaping, fixed allocation, NetFlow, description and reset-at-disconnect, between vCenter 9.1.1 and 9.0.2 in both directions.

Zips without a settings file (exported with v1.1.x) are restored as before, without the check.

### Delete

1. Pick the VDS, then the port groups to delete.
2. Port groups still in use by VMs are flagged — deleting those will fail server-side until the VMs are moved.
3. The script offers a safety export to zip first, then requires a typed `YES` before deleting anything.

## Requirements

| Requirement | Notes |
|---|---|
| PowerShell 7.4+ | VCF.PowerCLI 9.x needs PowerShell 7 ([KB 409981](https://knowledge.broadcom.com/external/article/409981)); Windows ships 5.1, so start the script from `pwsh` |
| VCF.PowerCLI 9.0+ | `Install-Module -Name VCF.PowerCLI -Scope CurrentUser` (VMware.PowerCLI 13+ also works) |
| Network access | HTTPS to vCenter Server |

Setting up PowerShell 7 and VCF.PowerCLI on a jump host, with or without internet access, and keeping one PowerCLI version per host: [Jump Host: PowerShell 7 and VCF PowerCLI](https://vcf-planning.hollebollevsan.nl/docs/42-jump-host-powershell/).

**Which PowerCLI it loads.** The script imports only `VMware.VimAutomation.Vds` (and what it requires), not the whole VCF.PowerCLI bundle. If PowerCLI modules of different versions are already loaded in the session, or the import fails, it stops with the short error, the loaded modules and a link to the jump-host guide above: run it from a clean `pwsh -NoProfile` and keep one complete PowerCLI version per host. (v1.2.1 picked a PowerCLI build itself; v1.3.0 dropped that and `-PowerCLIBuild`, because it hid a broken jump host that other tools still fail on.)

## Usage

```powershell
# Fully interactive, including the vCenter (saved ones as numbers)
.\Invoke-VDSPortGroupManager.ps1

# Fully interactive for one vCenter — pick the mode from a menu
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc01.vcf.lab

# Export selected port groups (default backup directory: .\Backups)
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc01.vcf.lab -Mode Export

# Export to a specific directory
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc01.vcf.lab -Mode Export -BackupDirectory C:\Backups\VDS

# Import, and pick the backup folder in a dialog: press B at the directory prompt
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc02.vcf.lab -Mode Import

# Import port groups from backups in a given folder
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc02.vcf.lab -Mode Import -BackupDirectory C:\Backups\VDS

# Import and rename with a prefix and suffix
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc02.vcf.lab -Mode Import -NamePrefix "NEW-" -NameSuffix "-v2"

# Import onto a switch with other uplink names (e.g. a VCF-built switch)
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc02.vcf.lab -Mode Import -UplinkMap @{ 'Uplink 1' = 'uplink1'; 'Uplink 2' = 'uplink2' }

# Export or import by name, without the picker (names or wildcards)
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc01.vcf.lab -Mode Export -PortGroupName 'pg-*-prod', 'VLAN100'
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc02.vcf.lab -Mode Import -BackupName 'pg-*-prod'

# Unattended: switch, port groups and mode as parameters (credential saved by an earlier interactive run)
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc01.vcf.lab -Mode Export -VDSwitchName 'vds-01' -PortGroupName 'pg-*'

# Delete port groups (flags in-use port groups, offers safety export, requires typed YES)
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc01.vcf.lab -Mode Delete

# Preview a delete or an import: what would happen, nothing changed
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc01.vcf.lab -Mode Delete -DryRun

# Lab environment with self-signed certificate
.\Invoke-VDSPortGroupManager.ps1 -vCenterServer vc01.vcf.lab -Mode Export -SkipCertificateValidation
```

## Parameters

| Parameter | Default | Purpose |
|---|---|---|
| `-vCenterServer` | *(asked)* | FQDN or IP of the vCenter Server. Left out: the script asks for it and lists the vCenters with a saved credential as numbers (1.8.0) |
| `-Mode` | interactive menu | `Export`, `Import`, or `Delete` |
| `-BackupDirectory` | `Backups\` next to the script; an interactive run asks (Enter, `B` = folder browser, or a path) | Where zips are written (Export) or read (Import) |
| `-LogDirectory` | `Logs\` next to the script | Where the per-run log file is written |
| `-NamePrefix` / `-NameSuffix` | none | Rename port groups on import; prompted for interactively when name clashes are detected |
| `-UplinkMap` | none | Import: source uplink name → target uplink name, e.g. `@{ 'Uplink 1' = 'uplink1' }`; prompted for interactively per missing name |
| `-PortGroupName` | none | Export / Delete: port group names or wildcards to act on, instead of the picker |
| `-VDSwitchName` | none | All modes: exact name of the VDS, instead of the switch menu; an unknown name stops with the list of switches. Creating a new VDS on import stays interactive |
| `-BackupName` | none | Import: backup zip names or wildcards (with or without `.zip`), instead of the picker |
| `-CredentialPath` | `<vCenterServer>.cred` next to the script | Alternate saved-credential file |
| `-ResetCredentials` | off | Force a new credential prompt |
| `-SkipCertificateValidation` | off | Accept a certificate this machine does not trust (lab use). Without it the script asks whether to go on without the check for this run; an unattended run stops with exit code 2 (before W38 such a vCenter was connected silently) (1.8.0) |
| `-DryRun` | off | Import and Delete: show what would be imported or deleted (`[DryRun] Would ...` lines, "would" in the summary) without changing anything (1.9.0). Import runs the same checks (names in use, uplink mapping, private VLAN map); Delete skips the safety backup and the YES question. Ignored with a warning in Export mode |

## Credentials

On first run the script prompts for credentials and saves them encrypted to `<vCenterServer>.cred` next to the script (`Export-Clixml`, DPAPI-protected, tied to the current Windows user and machine). Subsequent runs reuse the file automatically. Use `-ResetCredentials` to force a new prompt, or `-CredentialPath` to point at a different file.

Credential files are excluded from git via `.gitignore`.

## Output

| Path | Content |
|---|---|
| `Backups\` (default) | Exported port group zip files `<portgroup>.zip`, and settings files `<portgroup>.json` |
| `Logs\` | Timestamped log file per run |

Both directories are created automatically and excluded from git.

## Testing in a lab

`tests/New-VPGMUplinkTestSet.ps1` builds a test set in a **lab** vCenter (`-Mode Create`): two host-less switches, `VPGM-T-Src` (uplinks `Uplink 1/2`) and `VPGM-T-Dst` (`uplink1/2`, like VCF), and seven port groups on the source covering VLAN, trunk with inherited order, ephemeral binding, explicit failover order, traffic shaping, fixed allocation, NetFlow, a description, private VLANs 601 (isolated) and 602 (community), and MAC learning. `VPGM-T-Dst` has private VLAN 601 but not 602, so the import of `VPGM-T-Pvlan602` has to be skipped with a clear message. A VM vNIC network resource pool case (`VPGM-T-Nioc`) is added when vCenter accepts NIOC on a host-less switch; on 9.0.2 it doesn't, and the script says so. `-Mode Show` lists their settings side by side; `-Mode Remove` deletes the two switches. It only touches `VPGM-T-*` objects and uses the same `.cred` file as the main script.

`tests/New-VPGMScaleSet.ps1` builds a large set for scale tests: 1500 port groups over three host-less switches (VLAN, trunk, PVLAN, teaming, security, traffic shaping; 100 per vSphere task, under a minute), and with `-WithTargetSwitch` an empty switch to import into. `-Mode Remove` deletes every `VPGM-S-*` switch. Scale on VCF 9.1.1 (2026-11-19): export about 0.35 s and import about 3 s per port group; PVLAN port groups fall back to the settings file on import (#25).

Test cases and results: `tests/TESTPLAN.md`. Suggested run: Create, Export from `VPGM-T-Src`, Import onto `VPGM-T-Dst` without a map (the port groups with their own uplink order are reported and can be skipped), Import with `-UplinkMap`, Export the result and compare the `Spec` in the settings files, Remove.

Lab findings (Holodeck, vCenter 9.1.1 and 9.0.2, 2026-11-13):

- A port group backup zip from vCenter 9.1.1 can't be restored on 9.0.2 (*"Uncompress and Deserialize failed on backup config blob"*); the other direction works.
- `SecurityPolicy` and `MacManagementPolicy` overlap. `MacManagementPolicy` has one inherited flag for the whole object, so sending it makes every security setting explicit; the rebuild leaves it out unless MAC learning is set explicitly.
- In the API, a port group's uplink order is only active and standby; unused uplinks are everything else, so they need no mapping.

Lab findings (vCenter 8.0 U3k build 25600417 to Holodeck vCenter 9.1.1 build 25784172, v1.4.0, 2026-11-16):

- Export from 8 and import onto `VPGM-T-Dst` on 9.1.1 with `-UplinkMap @{ 'Uplink 1' = 'uplink1'; 'Uplink 2' = 'uplink2' }` and `-NamePrefix 'V8-'`: 4 of 4, and every setting `-Mode Show` lists (plus NetFlow, reset at disconnect and the description) equal to the source.
- A zip from vCenter 8 restores on 9.1.1: the port group with an inherited uplink order came back from vCenter's own backup; the other three were rebuilt from the settings file with the mapped names.
- `-UplinkMap` takes a hashtable, which `pwsh -File` can't pass; call the script with `pwsh -Command "& .\Invoke-VDSPortGroupManager.ps1 ... -UplinkMap @{ ... }"` or from a PowerShell prompt. In a scheduled task, end the command with `; exit $LASTEXITCODE`: without it, `-Command` reports its own 0 or 1 instead of the script's exit code.
- Exit codes: 0 = done, 1 = one or more port groups failed (since 1.6.1), 2 = stopped for lack of console input. A failed port group is logged in red as `FAILED` and listed with its reason in the mode's summary; the summary is red with failures, yellow with only skips, green otherwise.
- Delete always asks for a typed `YES`, so it never runs unattended; Export and Import can (#11).
- vSphere 7 sources are not tested and out of scope.

## History

This script started life as `Manage-VDSPortGroups.ps1` in a general scripts repo and graduated to its own repository in July 2026 — see the `<# CHANGELOG #>` block in the script for the full list of improvements made along the way.

## Author

Paul van Dieen – [hollebollevsan.nl](https://www.hollebollevsan.nl)

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 Paul van Dieen.
