# IPAbleach

A GitHub Actions workflow that repairs dylib load-command problems in iOS IPA files: duplicate references and references to files that are no longer in the bundle. These are what make an already-patched app crash at launch after re-signing.

It runs on a GitHub-hosted macOS runner, edits Mach-O load commands directly in pure Python (no third-party dependencies), and uploads the cleaned IPA as a build artifact.

> [!IMPORTANT]
> **For pre-patched IPAs only.** Tweaked builds from other sources can contain duplicate or broken dylib references that crash the app after re-signing.

## Features

- **Report mode** lists every non-system dylib reference and flags duplicates and references to missing files.
- **Duplicate removal** keeps one reference per dylib.
- **Dangling reference removal** drops load commands that point to files not present in the bundle.
- **Pattern stripping** removes references (and the files, if orphaned) matching names or globs you choose.
- Works on the main executable, app extensions, frameworks and embedded dylibs, including fat binaries.
- Warns when the main binary is still FairPlay-encrypted.
- Fails the job if duplicates remain after cleaning.

## Background

dyld refuses to launch an app whose binary lists the same dylib more than once, and it aborts if a referenced dylib can't be found. Both usually come from an IPA being patched more than once, from injected files being deleted without removing their load commands, or from injecting a tweak into a build that already contains it.

| Termination reason in the crash log | Meaning | Mode that addresses it |
| --- | --- | --- |
| `duplicate linked dylib '<path>'` | The same dylib appears twice in the load commands | `dedupe` |
| `Library not loaded: <path>` | A referenced dylib file isn't in the bundle | `auto` |
| (no crash, unwanted embedded tweak) | You want specific dylibs gone | `strip` |

## Not covered

- Decrypting FairPlay-protected binaries.
- Entitlement, provisioning or certificate problems.
- Re-signing. Sign the output with your own tool and credentials.

## Setup

1. **Fork this repository** (or copy `.github/workflows/clean-ipa.yml` into your own repo).
2. Open the **Actions** tab of your fork and click the green button to enable workflows. Forks have them disabled by default.
3. Select **Clean IPA** in the sidebar, then **Run workflow**.

## Inputs

| Input | Description |
| --- | --- |
| `ipa_url` | Direct download URL of the IPA. Share pages (Drive, Dropbox, etc.) won't work unless converted to direct links. |
| `mode` | `report`, `dedupe`, `auto` (default) or `strip`. |
| `strip_patterns` | `strip` mode only. Comma-separated names or globs, no spaces, e.g. `Example.dylib,*Substrate*`. |
| `delete_orphans` | Delete removed dylib files once nothing references them. Default: on. |
| `remove_old_signature` | Delete `_CodeSignature` folders and `embedded.mobileprovision`. Default: on. |

## Modes

| Mode | Changes the IPA | Behavior |
| --- | --- | --- |
| `report` | No | Lists non-system dylib references in the main binary and extensions, plus problem entries in other binaries, flagged `DUPLICATE` or `FILE MISSING`. |
| `dedupe` | Yes | Keeps one reference for each repeated dylib. |
| `auto` | Yes | `dedupe`, plus removes non-weak references whose files are missing from the bundle. `libswift*` and weak links are left alone. |
| `strip` | Yes | `auto`, plus removes every reference matching `strip_patterns`. |

## Usage

1. Run **`report`** and read the **Summary** page of the run.
2. Run **`auto`**, or **`strip`** with patterns if you want specific dylibs removed.
3. Download the `clean-ipa` artifact from the bottom of the run page and unzip it to get `clean.ipa`.
4. Sign `clean.ipa` **once** with your signing tool.
5. If you want tweaks, add them in your tool's injection step, only once.

> [!CAUTION]
> **Don't inject a dylib the IPA already contains.** Double injection is exactly what creates the duplicate-dylib crash. After cleaning, add a tweak only if the cleaned IPA doesn't already have it.

> [!NOTE]
> **Pre-patched IPAs are often meant to be signed as-is.** If a build already launches, leave it alone. Stripping a tweak's references also removes that tweak's features. When unsure, `report` changes nothing.

## Reading the output

- The run **Summary** lists every change, per binary. References can show up in the main binary and in app extensions, so check each line.
- The **Verify with otool** step prints the remaining non-system dylibs in the main binary and any duplicates.
- A green run means no duplicate references remain in any binary.


## Notes and limitations

- Load commands are edited in place, which invalidates the existing code signature. Re-sign the ipa.
- Removing a dylib reference removes whatever behavior that library provided. Review the `report` output before stripping.
- Weak references (`LC_LOAD_WEAK_DYLIB`) to missing files are left alone by `auto`, because dyld tolerates them. Use `strip` with a pattern to remove them.
- Missing-file detection checks common bundle locations (`Frameworks/`, the app root, the binary's own directory, and extension-relative paths). Unusual layouts may be misdetected.
- 32-bit slices and big-endian Mach-O files are unsupported.
- The tool changes load commands only. It doesn't alter code, entitlements or resources.

## Alternative

[zsign](https://github.com/zhlynn/zsign) can remove dylibs while signing using repeated `-D` options, and requires your own certificate and provisioning profile. It has no reporting or automatic duplicate detection.

## Disclaimer

Use this only on IPAs you own or are licensed to modify. Modifying third-party software may violate its terms of service or applicable law. The software is provided as-is, without warranty.
