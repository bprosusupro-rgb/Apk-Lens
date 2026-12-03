# APK Lens

**Offline APK inspection for Meta Quest 3S.** Choose an APK, follow the animated scan, and review the findings before deciding whether to install it.

[Download APK Lens v1.3](https://github.com/bprosusupro-rgb/Apk-Lens/releases/tag/v1.3)

## What it checks

| Area | What the report shows |
| --- | --- |
| Integrity | APK signature verification, signer fingerprint, file SHA-256, and unusual archive entries |
| Permissions | Sensitive permissions and services, with a full list you can expand |
| Compiled Android code | DEX references to dynamic code loading, command execution, screen capture, and other sensitive APIs |
| Malware indicators | Combinations that can be associated with ransomware, spyware, device lockout, and credential theft |

Scans run locally without installing or executing the selected file. APK Lens accepts individual APKs up to 1 GiB and inspects up to 64 MiB of DEX data per scan.

## Install on Meta Quest

1. Download `APK-Lens-Quest.apk` from the release.
2. With developer mode and USB debugging enabled on your Quest, connect it to your computer and approve the debugging prompt.
3. Install with Android Platform Tools.

   ```sh
   adb install -r APK-Lens-Quest.apk
   ```

4. Open **APK Lens** from **Unknown Sources**, select **Choose APK**, and pick a file. If your headset has no compatible file picker, try sharing the APK from a file manager to APK Lens.

## How to read the results

A flagged API can have a legitimate purpose. A clean report can still miss malware. APK Lens performs static checks, so it cannot tell whether a referenced API actually runs. Native library code and the contents of embedded APKs are outside the scan. The signed build and scanner checks were verified off-device. Installation and the file picker still need verification on a physical Quest 3S.
