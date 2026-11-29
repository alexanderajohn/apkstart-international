# Windows 1.0 candidate evaluation

**Release Blocked.** The candidate identifies itself as `1.0.0-rc.1`. This is an unsigned evaluation of the fork. The latest verified build links and revision IDs are in [DEVELOPMENT_PROGRESS.md](DEVELOPMENT_PROGRESS.md).

## Install the evaluation build

1. Use the linked CI run for the exact revision. Download either the Windows Portable artifact or the Windows Setup artifact. Extract the ZIP to a new folder. Keep an offline backup of any existing ApkStart Profile and its AVD.
2. For Portable, keep all files together and open `ApkStart International.exe`. For Setup, compare the EXE's SHA-256 from `Get-FileHash -Algorithm SHA256 .\ApkStart-International-1.0.0-rc.1-Setup.exe` with the revision-specific checksum before starting the installer. For `67e4de7d`, the verified Setup EXE SHA-256 is `2bfea6a40397c2aeb7d8d32c110152a2db5d12732d7fe2c962daf6c0a1d934fd`. The Setup archive includes `SHA256SUMS`. The tester kit also supplies `SETUP-EXE-SHA256.txt`. The executable is unsigned.
3. For an Android trial, use a Windows x64 test machine with hardware virtualization and a disposable Profile. Obtain the SDK and system image under their applicable terms. Record the runtime build, GPU driver, CPU, Hyper-V/WHPX configuration and signed fixture APK digest. Follow [LIVE_ANDROID_VALIDATION.md](LIVE_ANDROID_VALIDATION.md).
4. Quit the guest and ApkStart before changing versions. Keep the previous verified Setup and an offline Profile backup. The CI rollback exercise switches application binaries while checking disposable catalog and userdata files. Real AVD rollback compatibility requires separate validation.

## Candidate quality gates

| Gate | Evidence collected by the project | Evidence required for Stable |
| --- | --- | --- |
| Windows tests and binaries | Exact revision, two Windows Node versions, packaged UI smoke, Windows Portable and Setup artifacts in CI. The candidate workflow inventories every portable file and verifies the listing again. | Successful candidate run, signed binaries, reproducible distribution procedure and manual Windows 10/11 desktop tests. |
| Install and Profile ownership | The [Linux guest](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216351000/job/141201239172) passed 26/26. The [default Windows guest](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216351000/job/141201239177) passed 19/26. On a separate Windows host App Manager showed a system nonresponding dialog for both the [universal and split formats](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216351000/job/141201239140). | Resolve intermittent foreground failures. Exercise low disk, interrupted commit and unrelated emulators on Windows 10/11. |
| Packaged Windows desktop | [API Demos](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216351000/job/141201238945) and [Fossify Calculator](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216351000/job/141201239185) installed via Explorer, opened from Profile-specific shortcuts and reached the foreground. Their Windows controls passed maximize, restore and minimize checks. | Verify native content, fullscreen, restart, scaling and GPU drivers on physical Windows 10/11. |
| Startup and performance | The [720p guest](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216351000/job/141201239170) passed Quick Boot and app-private persistence. Its XAPK launch check could not inspect the Android UI. On the default Windows guest the Quick Boot probe could not confirm ADB authorization and the last two steps did not run. | Reproduce and resolve intermittent resume failures. Exercise crash recovery and multi-hour workloads on physical Intel/AMD and GPU configurations. |
| Backup and migration | [Encrypted migration](https://github.com/alexanderajohn/apkstart-international/actions/runs/46216351000/job/141201239179) passed 11/11 steps with 5,360,726,497 bytes across 34 files. After a cold boot the destination Profile retained app-private data. The source catalog and destination configuration were preserved. Both Profiles shared one Windows host. | Independent host migration with snapshots, physical power interruption and Windows 10/11 device coverage. |
| International UX | EN/VI/ZH catalog checks and selected packaged controls. | Complete wizard, error, scaling and keyboard workflows in all three languages. |
| Security and distribution | Scoped IPC, SDK checksum verification, dependency inventory and offline signature verification. | Release key custody, actual signed rollback, third-party notices and redistribution review. Independent audit has not occurred. |

## Comparison with the imported upstream release

Comparison point is RoutineMiku/apkstart v0.5.7, commit `c5ee14be9ce75e05761a537c4286688fcdb7a7de`. It describes changes visible in the two source trees.

| Area | Imported upstream | International candidate |
| --- | --- | --- |
| Windows launcher | Electron desktop, emulator provisioning, per-app windows and shortcuts | Retains launcher architecture, adds Profile-qualified links and serializes window attachment |
| Install | APK and split installation through ADB and local cache | Explicit approval, immutable staged payloads and per-part digests, guest/package checks before commit |
| User data | Shared application data and default AVD | Named Profiles, encrypted backup, staged restore, migration and retained originals |
| Internationalization | Chinese-first launcher and documentation | EN/VI/ZH catalogs and language selection, with remaining untranslated flows tracked |
| Distribution | Upstream Windows packaging and update identity | Separate product identity, unsigned CI evaluation packages, disabled automatic replacement and offline verification |

No comparative hardware test has established a speed or compatibility advantage over upstream.
