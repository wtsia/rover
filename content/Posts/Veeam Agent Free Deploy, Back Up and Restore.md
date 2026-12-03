## What the Free edition can and can't do

Free gives you full-image backups to a network share and bare-metal restore to any PC. What it takes away is automation of the job setup and built-in tamper-proofing, so this guide does those two parts by hand and on the storage side.

| Task | On Free | How this guide handles it |
| --- | --- | --- |
| Install on many PCs | Scripted, silent | Action1 package (Part 2) |
| Backup job setup | By hand on each PC. Free can't import a config file. | 5-minute checklist per PC over remote desktop (Part 3) |
| Number of jobs | One per PC | One "entire computer" job |
| Backup targets | Local drive, network share, or a Veeam Backup & Replication repository | Network share |
| Object storage with immutability | Not available | Snapshots and a pull copy on the storage side (Part 5) |
| Schedule | Daily at a set time, plus triggers such as lock, log off, or when the share becomes reachable | Daily + "when backup target is connected" |
| Recovery media ISO | Wizard or command line | One ISO per hardware model (Part 4) |
| Restore to a different PC | Yes | Part 6 |
| Central console and reporting | None | A script that checks backup ages on the share (Part 7) |
| Vendor support | Not included | Veeam forums and documentation |

Also missing on Free: synthetic full backups, long-term (GFS) retention, the backup cache for laptops away from the office, and the changed-block-tracking driver. None of them stops a basic daily backup.

## Before you start

You need Action1 already on the PCs, a NAS or file server with enough space, and two service accounts that no person uses day to day.

**Space:** plan for roughly the used disk space of each PC, plus 20 to 30 percent for the daily changes you keep.

Example names used in this guide. Replace them with yours:

| Example | What it stands for |
| --- | --- |
| `\\NAS01\Backups$` | The hidden share that holds every PC's backups |
| `svc-veeam-backup` | Account the agents use to write backups. Its password is typed into each PC's job once and stored there. |
| `svc-veeam-restore` | Read-only account an admin types in during a restore |
| `PC-PILOT01` | Your first test PC |
| `C:\RecoveryISO` | Local folder where the recovery ISO is built |

Give both service accounts long random passwords and keep them in your password manager. If they are domain accounts, deny them interactive and remote desktop sign-in by GPO so they can only be used over the network.

**Don't store the backups on the domain controller.** If the DC is lost, the backups go with it. A NAS that isn't joined to the domain is the better home, because a stolen domain admin password can't reach its admin panel.

## Part 1: Prepare the backup share

By the end of this part, only the backup account can write to the share, the restore account and admins can read it, and ordinary users can't see it at all.

Users never need access. The Veeam service on each PC signs in to the share with `svc-veeam-backup`, not with the account of whoever is logged on.

### Step 1.1: Set the permissions

| Who | Access | Why |
| --- | --- | --- |
| `svc-veeam-backup` | Read and write (Modify) | Writes new backups and removes expired ones |
| `svc-veeam-restore` | Read only | Typed in by an admin at restore time |
| Administrators | Full | Maintenance |
| Everyone else, including Domain Users | None | Users can't open, change or delete backups |

**On a NAS:** create a shared folder named `Backups$` (or tick "hide this share"), create the two accounts as local NAS users, and assign the access above. Turn off guest access and SMB1.

**On a Windows file server**, from an elevated PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path 'D:\Backups'
icacls 'D:\Backups' /inheritance:r
icacls 'D:\Backups' /grant:r `
  'NT AUTHORITY\SYSTEM:(OI)(CI)F' `
  'BUILTIN\Administrators:(OI)(CI)F' `
  'CORP\svc-veeam-backup:(OI)(CI)M' `
  'CORP\svc-veeam-restore:(OI)(CI)RX'

New-SmbShare -Name 'Backups$' -Path 'D:\Backups' `
  -FullAccess 'BUILTIN\Administrators' `
  -ChangeAccess 'CORP\svc-veeam-backup' `
  -ReadAccess 'CORP\svc-veeam-restore'
```

### Step 1.2: Test it

From any PC, open File Explorer and go to `\\NAS01\Backups$`.

1. Signed in as a normal user: you should get **access denied**.
2. With `svc-veeam-restore`: you can open the share but can't create a file.
3. With `svc-veeam-backup`: you can create and delete a test file.

You don't need a folder per PC. Veeam creates one for each computer's job inside the share.

### Why not make the files read-only after they're written?

It breaks the backups. Every run, Veeam updates its index file and merges the oldest changes into the full backup to enforce retention. The backup account must be able to modify and delete. Protection against deletion comes from the storage itself, in Part 5.

## Part 2: Install the agent with Action1

This is the one part of the Free edition you can fully automate. The installer runs silently and needs no license.

1. On your admin workstation, download **Veeam Agent for Microsoft Windows** from veeam.com (a free Veeam account is required). Check the file's **Digital Signatures** tab shows Veeam Software.
2. In Action1, add a custom package to the **Software Repository** and upload the installer EXE.
3. Set the silent install switches:

   ```
   /silent /accepteula /acceptthirdpartylicenses /acceptlicensingpolicy /acceptrequiredsoftware
   ```
4. Deploy it to `PC-PILOT01` first, then to the rest in batches.

Veeam's installer doesn't return the usual 0 for success. Its codes are:

| Code | Meaning | What to do |
| --- | --- | --- |
| 1000 | Installed | Nothing |
| 1101 | Installed, reboot needed | Restart the PC |
| 1001 | Only the prerequisites were installed | Restart, then run the install again |
| 1002 | Install failed | Check the PC, retry |

If your Action1 package lets you list success codes, add 1000 and 1101. If it doesn't, deploy this wrapper script with the installer instead. It translates Veeam's codes into the standard ones:

```powershell
$exe = Join-Path $PSScriptRoot 'VeeamAgentWindows.exe'
$p = Start-Process $exe -Wait -PassThru -ArgumentList `
  '/silent /accepteula /acceptthirdpartylicenses /acceptlicensingpolicy /acceptrequiredsoftware'

switch ($p.ExitCode) {
  1000    { exit 0 }      # installed
  1101    { exit 3010 }   # installed, reboot needed
  default { exit $p.ExitCode }
}
```

After the install, the agent sits in the system tray with no job. Nothing is backed up until you finish Part 3 on that PC.

## Part 3: Configure the backup job on each PC

This is the manual part. Free can't load a job from a file, so an admin sets it once per PC. It takes about five minutes each over Action1's remote desktop, and you use the same answers every time.

Sign in with an **admin** account. Changing the job needs administrator rights, so a standard user can't alter or remove it afterwards. A user who is a local admin on their PC can, so take local admin away from daily accounts.

1. Double-click the Veeam icon in the system tray. Choose **Add New Job** (the first launch may offer to create one).
2. **Name:** leave the default or use `Backup <PC name>`.
3. **Backup Mode:** choose **Entire computer**. This is what makes bare-metal restore possible.
4. **Destination:** choose **Shared folder**.
5. **Shared Folder:**
   - Path: `\\NAS01\Backups$`
   - Tick **This share requires access credentials** and enter `svc-veeam-backup` and its password.
   - **Keep backups for:** 14 days is a reasonable start.
6. **Advanced → Storage → Enable backup file encryption** (recommended): set a password and a hint. Encryption means anyone who reaches the share still can't read the data. Store the password in your password manager. **Without it, the backup can't be restored.** Use one password for all PCs or one per PC, but record which.
7. **Schedule:**
   - Tick **Daily at** and pick a time the PC is usually on, such as 12:30.
   - If the PC is off at that time: **Backup once powered on**.
   - Tick **When backup target is connected**, so laptops back up when they return to the office network.
8. **Summary:** tick **Run the job when I click Finish**, then **Finish**.

The first run copies the whole disk and can take an hour or more. Later runs only send what changed.

Before you disconnect, confirm the job shows a green **Success** and a new folder for that PC exists under `\\NAS01\Backups$`. Keep a simple list of PCs with the date each was configured, so none is missed.

## Part 4: Create the recovery media

The recovery media is a bootable USB or ISO that starts a dead or blank PC and runs the restore. You need **one per hardware model**, not one per PC, because each one carries the storage and network drivers of the PC that built it.

### Option A: The wizard (best for the first one)

1. On one PC of each model, open the Start menu → **Veeam → Create Recovery Media**.
2. Keep **Include hardware drivers from this computer** and **Include network connection settings** ticked.
3. Choose a USB drive to make a bootable stick directly, or **ISO image file** to save a file.
4. Finish the wizard. Label the stick with the model name.

Only the wizard can add extra drivers (for a model you don't have yet) or embed the backup decryption key.

### Option B: Scripted with Action1

Run this as an Action1 script on one PC per model. The command isn't on Veeam's list of paid-only features, but test it once on your pilot.

```powershell
$dir = 'C:\RecoveryISO'                      # no spaces allowed in this path
$iso = Join-Path $dir "$env:COMPUTERNAME.iso"
New-Item -ItemType Directory -Force -Path $dir | Out-Null

& 'C:\Program Files\Veeam\Endpoint Backup\Veeam.EndPoint.Manager.exe' /createrecoverymediaiso /f:$iso

# The command returns before the ISO is finished. Wait for the builder to exit.
Start-Sleep -Seconds 20
while (Get-Process 'Veeam.Endpoint.RecoveryMedia' -ErrorAction SilentlyContinue) {
  Start-Sleep -Seconds 15
}

if (Test-Path $iso) { "Created $iso" } else { Write-Error 'ISO was not created'; exit 1 }
```

Limits of the command line:

- It can't save straight to a network share. Build locally, then copy.
- The folder must already exist, and neither the path nor the file name may contain spaces.
- It includes only that PC's current drivers and network settings.

### Where to keep the ISOs

Copy each ISO to an admin-only folder on the NAS, **not** inside `Backups$`, and write at least one to a USB stick that lives in a drawer. A recovery ISO stored only on the server you're trying to recover is no use.

Rebuild the media after a major Veeam Agent upgrade or when a new hardware model arrives.

## Part 5: Protect the backups from being changed

Part 1 already stops **users**: they have no access to the share. What's left is the harder case, malware or an attacker with admin rights on one PC.

Every PC stores the `svc-veeam-backup` password so its job can run. Anything running as admin on that PC can recover it and delete every PC's backups. Free has no built-in immutability to stop that, so the protection has to live on the storage, out of reach of that account.

Use at least one of these. Two is better.

| Layer | What it does | How |
| --- | --- | --- |
| Snapshots on the NAS | Keeps read-only point-in-time copies the backup account can't touch | Schedule a daily snapshot of the backup folder and keep 14 to 30 days. Turn on immutable or locked snapshots if your NAS offers them. |
| Pull copy | A second copy that no PC has a password for | A second NAS or server **pulls** from `Backups$` with the read-only account on a schedule. Nothing pushes to it. |
| Offline copy | Survives anything on the network | Copy the share to a USB drive weekly, then unplug it. Rotate two drives. |

The detail that makes snapshots and pull copies work: the credentials that manage them (the NAS admin login, the second device's account) must be **different from anything stored on the PCs or in the domain**. Use a local NAS admin with its own password and MFA.

More hardening, in order of value:

- Enable backup encryption (Part 3, step 6), so a copied backup can't be read.
- Remove local admin rights from daily user accounts.
- Allow SMB to the NAS only from the office network, and block the NAS admin panel from user VLANs if you have them.
- For tighter containment, give each PC its own backup account and subfolder. One compromised PC can then delete only its own backups. It's more accounts to manage, so it suits small fleets.

Admins still read backups for a restore through `svc-veeam-restore`, or straight from a snapshot or copy if the live share was damaged.

## Part 6: Restore to the same or a different computer

Any PC's backup can be restored onto the same PC, a replacement, or a different model. Restores are hands-on: on Free, someone boots the recovery media and clicks through the wizard.

### Whole computer (bare-metal recovery)

You need the recovery USB, a wired network connection, the `svc-veeam-restore` password and, if you encrypted, the backup password.

1. Plug in the recovery USB and boot from it (usually F12, F9 or Esc at power-on to pick the boot device).
2. Wait for the Veeam Recovery Media screen. Check the network: click **Network Settings** if the PC has no address. Wired is far more reliable than Wi-Fi here.
3. Click **Bare Metal Recovery**.
4. **Backup Location:** choose **Network storage**, then **Shared folder**.
5. Enter `\\NAS01\Backups$` and the `svc-veeam-restore` account.
6. **Backup:** pick the computer whose backup you want. This is where you choose a **different** PC's backup if you're moving someone to a new machine.
7. **Restore Point:** pick the date. Enter the encryption password if asked.
8. **Restore Mode:** choose **Entire computer**.
9. Click **Restore** and wait. Then **Finish**, remove the USB and reboot.

**The restore erases the target PC's disk.** Check you're on the right machine.

### Restoring to different hardware

- **Drivers:** if the recovery screen sees no disk or no network, the media lacks that model's drivers. Use media built on that model, or add the drivers through the wizard in Part 4.
- **Smaller disk:** the new disk must hold the restored volumes. If it's smaller, choose **Manual restore** in Restore Mode and resize.
- **Two copies of one PC:** the restored machine has the old one's name and identity. Never have both on the network together.
- **Domain trust:** if sign-in fails with a trust relationship error, the image is older than the PC's current domain password. Sign in with a local admin and run `Test-ComputerSecureChannel -Repair -Credential (Get-Credential)`.
- **BitLocker:** restored drives come back unencrypted. Turn BitLocker on again.
- **Windows activation:** new hardware may need Windows reactivated.

### Just some files, from any PC's backup

1. On any PC with the agent installed, sign in as an admin.
2. In File Explorer, open `\\NAS01\Backups$` with `svc-veeam-restore` and go into the folder of the PC you need.
3. Double-click the `.vbm` file.
4. Pick a restore point and click **Open**. The backup opens like a folder tree.
5. Right-click what you need → **Copy To** and choose where to save it.

## Part 7: Monitor and test

Free has no central console, so a backup can fail quietly for weeks. Check from the share side instead: every healthy PC writes a new file there each day.

### Weekly check: which PCs are behind

Run this from an admin workstation, signed in to the share with `svc-veeam-restore`. It lists each PC's newest backup file and flags any older than three days.

```powershell
$share = '\\NAS01\Backups$'
$limit = (Get-Date).AddDays(-3)

Get-ChildItem $share -Directory | ForEach-Object {
  $newest = Get-ChildItem $_.FullName -Recurse -File -Include *.vbk, *.vib |
            Sort-Object LastWriteTime -Descending | Select-Object -First 1
  [pscustomobject]@{
    Computer   = $_.Name
    LastBackup = $newest.LastWriteTime
    Status     = if (-not $newest) { 'NO BACKUP' }
                 elseif ($newest.LastWriteTime -lt $limit) { 'STALE' }
                 else { 'OK' }
  }
} | Sort-Object Status, Computer | Format-Table -AutoSize
```

Laptops that have been out of the office will show as stale until they reconnect. Compare the list against your inventory too: a PC with no folder at all was never configured.

### On the PC

The tray icon shows a warning badge after a failed run, and the agent's control panel lists every session with its result. That's where to look once the script flags a machine.

### Test restores

A backup you've never restored is a guess. Put these on the calendar:

- [ ] Monthly: open one PC's backup and restore a single file (Part 6, last section)
- [ ] Every quarter: do a full bare-metal restore of one backup onto a spare PC or a blank virtual machine
- [ ] Every quarter: boot the recovery USB for each hardware model and confirm it sees the disk and the network
- [ ] After any password change: confirm jobs still run, and update the stored password on each PC if the backup account's password changed

## When to move past Free

Free works well up to roughly 10 to 15 PCs. Past that, the manual job setup and the lack of reporting cost more time than a license does.

| If you need | What adds it |
| --- | --- |
| Job settings pushed by script, no per-PC clicking | Workstation license (config import) |
| Backups that can't be deleted, even with stolen credentials | Workstation license + object storage with Object Lock |
| Laptops that back up while away from the office | Workstation license (backup cache) |
| One console for deployment, job policy and status | Veeam Backup & Replication. Its free Community Edition covers a small number of machines; check Veeam's current limit. |
| Hands-off restores started remotely | Agents managed by Veeam Backup & Replication |

Everything in this guide carries over: the share, the accounts, the recovery media and the restore steps stay the same.

## Sources

Veeam Agent for Microsoft Windows documentation, checked on the date above. Wizard labels can differ slightly between agent versions.

- [Product editions](https://helpcenter.veeam.com/docs/agentforwindows/userguide/license_editions.html): what Free leaves out
- [Scheduling settings in Free and Workstation editions](https://helpcenter.veeam.com/docs/agentforwindows/userguide/backup_job_schedule_free_desktop.html)
- [How to automate deployment and configuration](https://helpcenter.veeam.com/docs/agentforwindows/configurator/howto_automate.html): silent install switches and exit codes
- [Veeam forum: config import on the Free edition](https://forums.veeam.com/veeam-agent-for-windows-f33/exitcode-50-error-importing-config-t91578.html)
- [Creating recovery media with the command line](https://helpcenter.veeam.com/docs/agentforwindows/userguide/image_create_cmd.html)
- [How to perform bare metal recovery](https://helpcenter.veeam.com/docs/agentforwindows/userguide/howto_baremetal_recovery.html)
- [How to restore files from backup](https://helpcenter.veeam.com/docs/agentforwindows/userguide/howto_restore_files.html)
- [Backup immutability](https://helpcenter.veeam.com/docs/agentforwindows/userguide/backup_immutability.html): object storage only

Not from Veeam's documentation: the Action1 packaging steps, NAS snapshot and pull-copy advice, and the monitoring script are general practice. Test them on your pilot before relying on them.
