# CIS Windows Server 2022 – Simple playbooks for AWX

Hardening and audit playbooks for 16 controls from the CIS Microsoft Windows Server 2022 Benchmark, applied as **local policy** on each server.

## Repository layout
```
cis-win2022/
├── cis_win2022.yml            <- hardening playbook (changes settings)
├── cis_win2022_audit.yml      <- audit playbook (read-only, produces a report)
├── tasks/
│   └── set_secpol.yml         <- helper used by cis_win2022.yml (local security policy via secedit)
├── collections/
│   └── requirements.yml       <- ansible.windows (already included in the default AWX EE)
├── inventory_windows.ini      <- for CLI testing only (AWX uses its own inventory)
└── README_windows.md
```
The `tasks/` and `collections/` folders must be pushed together with the playbooks, at the **root** of the repository.

The playbooks only need the **ansible.windows** collection (no community collections). Local security policy settings are applied with the built-in Windows tool `secedit`.

## Target servers
- **Windows Server 2022 member servers and standalone servers only**
- Domain controllers and other Windows versions are skipped automatically with a `SKIPPED: ...` message
- A domain GPO that configures the same setting overrides the local value. Settings 1.1.x only affect **local accounts** on member servers (domain accounts follow the Default Domain Policy)

## AWX setup (one time)

**1. Prepare the Windows servers**
- WinRM must be enabled (HTTPS port 5986 recommended)
- The account used by AWX must be a member of the local **Administrators** group

**2. Credential** (Resources → Credentials → Add)
- Type: **Machine**
- Username: `DOMAIN\user` or `.\localadmin`, plus password
- Privilege Escalation: leave empty (not used on Windows)

**3. Inventory** (Resources → Inventories → Add) → add the Windows hosts, then set these **Variables** on the inventory or group:
```yaml
ansible_connection: winrm
ansible_port: 5986
ansible_winrm_transport: ntlm
ansible_winrm_server_cert_validation: ignore
```
(Use `kerberos` instead of `ntlm` if that is the standard in your environment.)

**4. Project**: same as the Ubuntu project (Git URL, branch, tick **Update Revision on Launch**).

**5. Job Template – hardening**
- Job Type: **Check** first, then **Run**
- Playbook: `cis_win2022.yml`
- Credential: the Windows machine credential
- Do **not** tick Privilege Escalation

**6. Survey (optional)**

| Question | Variable name | Type | Default |
|---|---|---|---|
| Password history | `password_history` | Integer (min 24) | 24 |
| Minimum password length | `password_minlen` | Integer (min 14) | 14 |
| New name for the Guest account | `guest_account_name` | Text | lcl_acct01 |

**7. Job Template – audit**: same settings, playbook `cis_win2022_audit.yml`, Job Type **Run**.

## Control list

| ID | Setting | How it is applied |
|---|---|---|
| 1.1.1 | Enforce password history = 24 | Local security policy via secedit (`PasswordHistorySize`) |
| 1.1.4 | Minimum password length = 14 | Local security policy via secedit (`MinimumPasswordLength`) |
| 1.1.5 | Password must meet complexity requirements = Enabled | Local security policy via secedit (`PasswordComplexity`) |
| 2.3.1.1 | Accounts: Guest account status = Disabled | Local security policy via secedit (`EnableGuestAccount`) |
| 2.3.1.2 | Limit local account use of blank passwords to console logon only = Enabled | `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\LimitBlankPasswordUse = 1` |
| 2.3.1.4 | Accounts: Rename guest account | Local security policy via secedit (`NewGuestName`) |
| 2.3.2.2 | Audit: Shut down system immediately if unable to log security audits = Disabled | `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\CrashOnAuditFail = 0` |
| 2.3.6.5 | Domain member: Maximum machine account password age = 30 | `HKLM\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters\MaximumPasswordAge = 30` |
| 18.5.11 | MSS: (WarningLevel) = 90% | `HKLM\SYSTEM\CurrentControlSet\Services\Eventlog\Security\WarningLevel = 90` |
| 18.10.8.1 | Disallow Autoplay for non-volume devices = Enabled | `HKLM\SOFTWARE\Policies\Microsoft\Windows\Explorer\NoAutoplayfornonVolume = 1` |
| 18.10.8.3 | Turn off Autoplay = Enabled: All drives | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer\NoDriveTypeAutoRun = 255` |
| 18.10.26.1.2 | Application log max size = 32768 KB | `HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\Application\MaxSize` |
| 18.10.26.2.2 | Security log max size = 196608 KB | `HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\Security\MaxSize` |
| 18.10.26.3.2 | Setup log max size = 32768 KB | `HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\Setup\MaxSize` |
| 18.10.26.4.2 | System log max size = 32768 KB | `HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\System\MaxSize` |
| 19.7.5.2 | Notify antivirus programs when opening attachments = Enabled | `HKU\<each profile>\Software\Microsoft\Windows\CurrentVersion\Policies\Attachments\ScanWithAntiVirus = 3` |

Every task is tagged with its CIS ID, so **Job Tags** / **Skip Tags** work the same way as in the Ubuntu playbooks.

## Notes
- **19.7.5.2 is a user setting.** The playbook writes it to the Default profile (used for new users) and to every existing user profile on the server. Run the playbook again after new users have logged in for the first time, or rely on the Default profile for them
- **2.3.1.4:** pick a Guest account name that does not reveal what the account is. Changing `guest_account_name` later renames it again
- **1.1.x:** after hardening, existing local passwords keep working. The new rules apply when a password is changed
- **Event log sizes** take effect when the Event Log service reads the policy (usually immediately, at the latest after a reboot)

## Audit report
Same format as the Ubuntu audit: PASS/FAIL per control with the **command, actual output and expected value**.
- Job output: tasks `REPORT - summary` and `REPORT - details per control`
- File on each server: `C:\ProgramData\CIS\cis_audit_report.txt`
- AWX job → Details → Artifacts: pass/fail counts and failed control IDs per host

Example output for one control:
```
[PASS] 2.3.1.2 - Ensure 'Accounts: Limit local account use of blank passwords to console logon only' is set to 'Enabled'
--------------------------------------------------------------------------
Command:
    $key = 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa'
    $name = 'LimitBlankPasswordUse'
    $v = (Get-ItemProperty -Path $key -ErrorAction SilentlyContinue).$name
    if ($null -eq $v) { $v = '(not set)' }
    "$key\$name = $v"
Output:
    HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\LimitBlankPasswordUse = 1
Expected: LimitBlankPasswordUse = 1
```

**Recommended flow:** Audit (baseline) → Hardening (Check, then Run on one test server) → Audit again → roll out to the other servers.

## Testing from the CLI (without AWX)
```bash
ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook -i inventory_windows.ini cis_win2022_audit.yml -k -u 'DOMAIN\user'
ansible-playbook -i inventory_windows.ini cis_win2022.yml --check -k -u 'DOMAIN\user'
```
