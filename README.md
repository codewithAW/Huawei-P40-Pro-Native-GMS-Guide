# Huawei P40 Pro — EMUI Downgrade, Native GMS Installation & USB Connectivity Fix

## Successfully Tested in December 2026

After multiple firmware downgrade attempts, failed installations, USB connectivity issues and Google authentication problems, I successfully installed native Google Mobile Services (GMS) on my Huawei P40 Pro and upgraded to EMUI 10.1.0.176.

This guide documents the entire process, including what worked, what failed and the mistakes that should be avoided.

## 1. Device Information

| Information | Details |
|---|---|
| Device | Huawei P40 Pro 5G |
| Hardware model | ELS-NX9 |
| Firmware model | ELS-N29 |
| Region | C432 — European version |
| Processor | Kirin 990 5G |
| Original firmware | EMUI 12.0.0.386 |
| Original preload | R5 |
| Bootloader | Locked |
| Root | Not required |
| Final firmware | EMUI 10.1.0.176 |
| Native GMS | Working |
| Testing date | December 3, 2026 |

## 2. Final Successful Route

```text
EMUI 12.0.0.386 (R5)
          |
          v
EMUI 11.0.0.260 (R5)
          |
          v
EMUI 11.0.0.230 (R6)
          |
          v
Multiple failed downgrade attempts
          |
          v
EMUI 11.0.0.202 (R6) via eRecovery
          |
          v
EMUI 11.0.0.208 (R6) via OTA
          |
          v
EMUI 10.1.0.131 (R5) via HiSuite Proxy
          |
          v
Googlefier + LZPlay
          |
          v
Failed microG account migration
          |
          v
Direct native Google account login
          |
          v
Working native Google Mobile Services
          |
          v
Official OTA update to EMUI 10.1.0.176
          |
          v
Successful result
```

## 3. Required Tools

The following tools were used during testing:

- Huawei HiSuite
- HiSuite Proxy 2.4.0.0
- HiSuite 10.1.0.550_OVE
- HiSuite for Linux
- Huawei Firmware Finder
- Googlefier
- LZPlay
- Android Debug Bridge (ADB)
- 7-Zip
- USB OTG drive

Not every tool listed above is required for the successful method. Some were used only during troubleshooting.

## 4. Useful Resources

- HiSuite Proxy: https://github.com/ProfessorJTJ/HISuite-Proxy
- Firmware Finder V1: https://professorjtj.github.io/
- Firmware Finder V2: https://professorjtj.github.io/v2/
- Downgrade Archive: https://professorjtj.github.io/Downgrade/
- Googlefier XDA: https://forum.xda-developers.com/t/googlefier-install-gms-on-huawei-honor.4180485/
- microG: https://github.com/microg/GmsCore
- APKMirror: https://www.apkmirror.com/

## 5. Initial Downgrade from EMUI 12

The phone originally ran:

```text
12.0.0.386(C432E3R5P5)
```

The objective was to downgrade to EMUI 10, install native Google services and eventually upgrade again while preserving GMS.

The initial downgrade to EMUI 11 was successful.

However, subsequent Dload installations changed the preload configuration from R5 to R6, introducing additional compatibility problems.

## 6. Failed Firmware Attempts

Several firmware versions were tested.

| Firmware | Method | Result |
|---|---|---|
| 11.0.0.260 R5 | HiSuite | Successful installation |
| 11.0.0.230 R6 | Dload | Successful installation |
| 11.0.0.168 R6 | Dload | USB connectivity problems |
| 11.0.0.202 R6 | eRecovery | Restored USB connectivity |
| 11.0.0.151 R6 | HiSuite Proxy | Installed but caused connectivity and update problems |
| 10.1.0.121 R5 | Dload | Failed |
| 10.1.0.176 R6 | Dload / HiSuite attempts | Failed |
| 10.1.0.131 R6 | HiSuite Proxy | Failed |
| 11.0.0.208 R6 | Official OTA | Successful |
| 10.1.0.131 R5 | HiSuite Proxy | Successful |
| 10.1.0.176 | Official OTA | Successful |

### Problems encountered

- Software installation failures
- USB data connectivity not working
- OTG connectivity failures on certain firmware versions
- HiSuite authorization errors
- Firmware package compatibility errors
- Software Update application problems
- HiSuite reporting invalid firmware
- Firmware downloads completing but installation failing

These failures demonstrated that downloading a valid firmware package does not necessarily mean the device will accept it.

## 7. Recovering the Phone Using eRecovery

When problematic firmware caused connectivity issues, Huawei eRecovery was used to restore:

```text
11.0.0.202(C432E3R6P4)
```

After restoration:

- PC USB connectivity returned.
- ADB connectivity returned.
- Fast charging worked.
- OTG worked.

The phone was then officially updated to EMUI 11.0.0.208.

This became the starting point for the successful EMUI 10 downgrade.

## 8. Successful Downgrade to EMUI 10.1.0.131

The breakthrough was selecting the R5 preload instead of the R6 preload.

### Required software versions

```text
HiSuite Proxy: 2.4.0.0
HiSuite: 10.1.0.550_OVE
Starting firmware: 11.0.0.208
Target firmware: 10.1.0.131
```

### Successful firmware combination

| Component | Firmware | ROM ID |
|---|---|---|
| BASE | ELS-LGRP4-OVS 10.1.0.131 | 409481 |
| CUST | ELS-N29-CUST 10.1.0.8(C432) | 382942 |
| PRELOAD | ELS-N29-PRELOAD 10.1.0.2(C432R5) | 382941 |

The previously attempted R6 preload combination failed.

Replacing the preload with the correct R5 package allowed the downgrade to complete.

### HiSuite Proxy configuration

```text
Version Type: Roll-back OS
BASE Point Version: Enabled
CUST Point Version: Enabled
PRELOAD Point Version: Enabled
CUST: Enabled
PRELOAD: Enabled
Old Firmware: Disabled
Force Auth Bridge: Disabled

Proxy IP: 127.0.0.1
Proxy Port: 7777
```

Firmware packages must match the device model, region and supported preload configuration.

Do not blindly copy these firmware IDs for a different Huawei device.

## 9. Firmware Authorization

During previous failed attempts, HiSuite downloaded firmware packages successfully but the phone refused to install them.

One rejected combination returned the following authorization statuses:

```text
BASE:    Status 0
CUST:    Status 1
PRELOAD: Status 2
```

Always check firmware authorization before proceeding.

A PowerShell command can be used to inspect the authorization response from HiSuite logs.

```powershell
$logFile = Get-ChildItem "$env:LOCALAPPDATA\HiSuite\log" `
    -Filter "SystemUpdate*.log" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1

$log = Get-Content $logFile.FullName |
    Select-String "GetAuthFile file=data=" |
    Select-Object -Last 1

if ($log.Line -match 'data=([^&]+)') {
    $json = [Text.Encoding]::UTF8.GetString(
        [Convert]::FromBase64String($Matches[1])
    )

    ($json | ConvertFrom-Json).approvedVersionList |
        Format-Table versionId,status,versionNumber
}
```

The final successful R5 combination installed correctly, although its complete authorization response was not independently recorded.

## 10. Connectivity After Downgrading to EMUI 10

After successfully installing EMUI 10.1.0.131:

| Feature | Status |
|---|---|
| Phone boot | Working |
| Wi-Fi | Working |
| Fast charging | Working |
| OTG | Working |
| Software Update | Working |
| PC USB data connectivity | Not working |
| Official .176 update | Available |

Despite the PC connectivity issue, Google services installation could continue directly on the phone.

No further downgrade was required.

## 11. Googlefier Installation

Googlefier was installed to prepare the phone for native Google Mobile Services.

The Huawei Backup restoration procedure was completed successfully, and the purple G application, commonly known as LZPlay, appeared.

However, another problem occurred.

### Googlefier Step 01 was unresponsive

Pressing button 01 produced no result.

Restarting the application did not resolve the issue.

### Working solution

The phone's date was temporarily changed to a date in 2021.

```text
Settings
  → System & updates
  → Date & time
  → Disable automatic date and time
  → Set the year to 2021
```

After changing the date, Googlefier Step 01 started working.

This was a critical breakthrough.

Automatic date and time should be restored when attempting Google account authentication.

## 12. microG Authentication Problems

Googlefier installed an older version of microG to facilitate Google account login.

Unfortunately, the old microG version had serious authentication problems.

### Old microG issues

- Google sign-in took an extremely long time.
- Authentication sometimes failed.
- Google displayed an error message.
- Repeated login attempts were unsuccessful.

### Testing the latest Huawei-specific microG

A newer Huawei-specific microG APK was downloaded from the official microG GitHub repository.

The Huawei build can be identified by:

```text
com.google.android.gms-*-hw.apk
```

The newer version successfully completed Google account authentication.

However, it introduced another problem.

### Account removal after uninstalling microG

Whenever microG was uninstalled:

- The Google account disappeared from system settings.
- Google Play Store crashed immediately.
- Native Google Play Services did not function correctly.
- Google account migration failed.

Installing Google Account Manager alongside the newer microG did not reliably resolve this problem.

The newer microG worked for authentication but was unsuitable for the account migration procedure being attempted.

## 13. Other Failed GMS Attempts

The following approaches were tested without producing a complete native GMS installation:

| Method | Result |
|---|---|
| Original Googlefier microG | Authentication problems |
| Latest Huawei microG | Login successful |
| Removing latest microG | Google account removed |
| Updating only Play Store | Play Store opened, but native GMS remained incomplete |
| Installing Google Account Manager alongside microG | Account migration remained unsuccessful |
| Repeated microG login attempts | Did not provide a reliable solution |
| Registering GSF ID | Did not grant official certification |

Additional problems included:

- Google Play Store opening and closing immediately.
- YouTube reporting device incompatibility.
- Google Play Services being unavailable.
- Google Play Services update failures.
- APK permission conflicts.
- Conflicting Google package installations.

The major problem was not the processor or Android version. It was the incomplete transition from microG to native Google services.

## 14. Final Solution — Native Google Account Login Without microG

Instead of continuing to use microG, the installation was completed using native Google components.

The components used during the final troubleshooting procedure included:

| Application | Version / Description |
|---|---|
| Google Account Manager | 7.1.2 |
| Google Services Framework | Compatible native Google version |
| Google Play Services | 21.24.56 |
| Google Play Store | Updated Android 10-compatible version |
| microG | Removed |

The successful approach was:

1. Remove microG and resolve any conflicting Google packages.
2. Ensure the required native Google components are installed.
3. Restart the phone.
4. Open system Settings.
5. Navigate to Users & accounts.
6. Select Add account.
7. Select Google.
8. Sign in directly using the native Google authentication interface.
9. Open Google Play Store.
10. Test Google services.

```text
Settings
  → Users & accounts
  → Add account
  → Google
  → Sign in
```

This direct login method finally worked.

There was no longer a need to rely on microG for account authentication.

**Important:** Googlefier and LZPlay had already been used to prepare the phone. This does not establish that simply sideloading four Google APKs onto an untouched P40 Pro will work.

The exact final versions of every installed Google component were not separately captured.

## 15. Updating the Google Play Store

The original Play Store installed by Googlefier was outdated.

A newer compatible Play Store APK was installed over the existing version.

Recommended APK characteristics:

```text
Package: com.android.vending
Android: Compatible with Android 10
Architecture: Universal or compatible ARM64
DPI: nodpi
```

After updating, the Play Store opened successfully.

Native Google account login was subsequently completed without microG.

Avoid randomly updating Google Play Services during the installation process, as incompatible versions can introduce additional errors.

## 16. Play Protect Certification

Despite successfully installing Google services, the device continued to report:

```text
Device is not certified
```

The Google Services Framework ID was registered using Google's registration page:

https://www.google.com/android/uncertified/

However, registration did not make the device officially Play Protect certified.

This is an important distinction:

- Native Google services can function on an uncertified device.
- Successful Google account login does not grant official certification.
- Registering a GSF ID does not guarantee Play Integrity compatibility.
- Certain banking applications, Google Wallet and other security-sensitive applications may remain incompatible.

Do not reinstall the entire Google suite solely because Play Protect certification is missing.

## 17. Successful Upgrade to EMUI 10.1.0.176

After native Google services started working, the phone was updated using the official OTA update available in system settings.

```text
EMUI 10.1.0.131
        |
        | Official OTA
        v
EMUI 10.1.0.176
```

The update completed successfully, with the working setup retained.

### Final result

- Native Google Mobile Services working.
- Google account authentication working.
- Google Play Store working.
- Official firmware update successful.
- No dependency on microG for Google account authentication.
- No root required.
- No bootloader unlock required.
- No physical modification of the phone required.

Official Play Protect certification was not established.

## 18. Additional Experiments

Several other approaches were investigated during troubleshooting.

### Huawei USB Update Tool

The open-source Huawei USB Update Tool was compiled and tested on Linux.

Repository:

https://github.com/Dlltec/huawei-usbupdate-tool

Internal tests completed successfully, but compatibility with the Kirin 990 platform was not established.

It was not used to perform the successful downgrade.

### ADB and Fastboot

ADB and Fastboot were used to investigate:

- Device model information.
- Firmware version.
- Bootloader status.
- Verified Boot status.
- Firmware partition information.

The bootloader remained locked.

Restricted Fastboot commands were rejected by the device.

No partition modifications, bootloader unlocking or OEMINFO modifications were required for the successful result.

## 19. Important Lessons Learned

### 1. Firmware preload matters

Using R6 instead of R5 caused repeated downgrade failures on this particular device.

### 2. A valid firmware archive is not necessarily installable

Even firmware files that pass integrity checks can fail Huawei's authorization and compatibility checks.

### 3. Avoid unnecessary Dload downgrades

Dload attempts introduced additional connectivity problems during testing.

### 4. eRecovery can restore functionality

Returning to EMUI 11.0.0.202 restored connectivity after problematic installations.

### 5. Googlefier has a date-related issue

Changing the phone's date to 2021 fixed the unresponsive Step 01 button.

### 6. Latest microG is not always suitable for native GMS installation

Although the latest Huawei microG authenticated successfully, removing it also removed the Google account.

### 7. Direct native Google login worked

This resolved the account migration problem in the tested configuration.

### 8. Official OTA updates are preferable

The official update from EMUI 10.1.0.131 to 10.1.0.176 completed successfully.

### 9. Play Protect certification is separate from GMS functionality

Working Google services do not automatically make the phone officially certified.

## 20. Final Recommended Flow

For users with a compatible Huawei P40 Pro C432 configuration:

```text
Check device model and original preload
                 |
                 v
Back up important data
                 |
                 v
Downgrade to compatible EMUI 11
                 |
                 v
Reach EMUI 11.0.0.208
                 |
                 v
Install EMUI 10.1.0.131
using compatible BASE + CUST + PRELOAD
                 |
                 v
Install Googlefier and restore LZPlay
                 |
                 v
If Step 01 is unresponsive,
temporarily change date to 2021
                 |
                 v
Prepare native Google components
                 |
                 v
Restore automatic date and time
                 |
                 v
Attempt native Google account login
                 |
                 v
Verify Google Play Store and GMS
                 |
                 v
Update to .176 using official OTA
                 |
                 v
Verify functionality again
```

## 21. Future Testing

- Upgrade to EMUI 11 while retaining native GMS.
- Upgrade to EMUI 12 while retaining native GMS.
- Test Google push notifications.
- Test Google Maps location accuracy.
- Test Android Auto.
- Test Play Integrity compatibility.
- Record exact final Google component versions.

## Disclaimer

This documentation is based on personal testing performed on a specific Huawei P40 Pro C432 device.

Results may differ depending on the model, firmware version, regional configuration, preload, Huawei authorization status and changes to Google's authentication systems.

Downgrading firmware can cause data loss, connectivity problems or device failure.

Googlefier and LZPlay are unofficial installation methods. LZPlay requests powerful device-management privileges, and older Google components may contain unresolved security vulnerabilities.

Always back up your data and verify firmware compatibility before attempting any procedure.

Proceed at your own risk.

## Credits

- Huawei firmware and Android development communities
- ProfessorJTJ — HiSuite Proxy
- bender_007 — Googlefier
- badmania98 — Huawei firmware and GMS troubleshooting guides
- microG developers
- XDA Developers community
- Open-source Huawei development community

---

**Documented by Abdul Waheed (codewithAW)**

**December 3, 2026**

After countless failed attempts, firmware downgrades, authentication problems and connectivity issues, the Huawei P40 Pro finally has working native Google services again.

Alhamdulillah.
