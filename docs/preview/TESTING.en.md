# Try ApkStart International on Windows

**Developer Preview 1.0.0-rc.1 · Windows x64 · unsigned**

This kit contains the original Portable and Setup archives from commit `67e4de7d9f9e5a2b5f7baf9e0ed53eea2a660cc8`. The tester workflow downloads both archives, checks their pinned hashes, verifies the Portable inventory and exercises both downloaded packages on Windows Server 2025.

1. Sign in to GitHub, download **ApkStart-International-Windows-Tester-Preview** and extract it into a new folder. Run `Get-FileHash .\portable.zip, .\setup.zip -Algorithm SHA256` in PowerShell and compare the results with `SHA256SUMS.txt`.
2. Choose one package. Extract all of `portable.zip` to a separate directory and open `ApkStart International.exe`, or extract `setup.zip` and run the `*-Setup.exe` file under `dist/release`. Compare the hash of the extracted EXE with `SETUP-EXE-SHA256.txt` in the outer kit before starting the installer. If your system requires a publisher signature, stop here.
3. Start with a new test Profile. Back up existing Profiles offline before trying an upgrade. The Android SDK and system image are obtained separately from Google.
4. Open a signed APK from a trusted source. Check the package name, Profile and SHA-256 in the approval dialog. Open the generated shortcut, minimize and restore the window, then try reopening it after restarting ApkStart.

On Windows Server 2025, API Demos and Fossify Calculator installed from Explorer and opened from their Profile-specific shortcuts. Their Android activities reached the foreground, and the Windows minimize, maximize and restore controls worked. Encrypted migration between two Profiles on one host preserved the app’s private data. Physical Windows 10/11 and migration between separate computers still need testing.

App Manager triggered an Android system nonresponding dialog with both the universal APK and the split set. The 720p guest resumed from Quick Boot, but Android UI inspection failed during the XAPK relaunch check. The default Windows guest could not confirm ADB authorization after Quick Boot. If reporting a failure, include the app version, package format, Windows version, CPU/GPU, boot mode and last successful step.

[Android results by host](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216351000) · [Original Windows builds](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216355583)
