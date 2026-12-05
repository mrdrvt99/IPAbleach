# IPAbleach

IPAbleach is a GitHub Actions-based utility designed to inspect, clean, and repair Mach-O dependencies inside pre-patched iOS IPA files.

It helps identify and resolve common dependency issues, including duplicate dylib load commands, missing library references, and unnecessary injected dylibs that may lead to compatibility issues or application crashes.

## Features

- **Dependency Scanning** — Scan Mach-O binaries throughout an IPA.
- **Duplicate Detection** — Identify and remove duplicate dylib load commands.
- **Missing Dependency Detection** — Find references to missing non-weak dylibs.
- **Dependency Cleanup** — Remove dangling non-weak dylib references.
- **Selective Dylib Stripping** — Remove selected dylib references using filename patterns.
- **Orphan Detection** — Identify and optionally delete dylib files left unused after stripping.
- **Universal Binary Support** — Process supported thin and universal Mach-O binaries.
- **Bundle-Wide Scanning** — Inspect application executables, frameworks, extensions, and embedded dylibs.
- **Post-Repair Verification** — Recheck modified binaries for duplicate and missing references.
- **GitHub Actions Reports** — Generate a cleaning report directly from your workflow.

### Usage

1. Fork this repository.
2. Navigate to the **Actions** tab.
3. Select **Clean IPA**.
4. Click **Run workflow**.
5. Provide the required workflow inputs.
6. Choose your preferred cleaning mode.
7. Start the workflow.
8. Download the processed IPA from the workflow artifacts.

### Workflow Inputs

| Input | Description |
|---|---|
| `ipa_url` | Direct download URL of the IPA file. |
| `mode` | Selects the cleaning mode. |
| `strip_patterns` | Comma-separated dylib filename patterns used in Strip mode. |
| `delete_orphans` | Deletes stripped dylib files that are no longer referenced. |
| `remove_old_signature` | Removes `_CodeSignature` directories and `embedded.mobileprovision`. |

**Important:** The `ipa_url` input must point directly to an IPA download. Website sharing pages and indirect download pages are not supported.

## Cleaning Modes

IPAbleach provides five cleaning modes, each designed for a different level of dependency inspection and modification.

### 1. Report

Performs a read-only inspection of the IPA without modifying its contents.

Reports:
- Duplicate dylib load commands.
- Missing non-weak dylib dependencies.
- Dependency information for the main executable and application extensions.

Use this mode when you want to inspect an IPA before making any changes.

### 2. Dedupe

Identifies and removes duplicate dylib load commands.

This mode is useful when an application contains repeated references to the same dynamic library.

### 3. Auto

Automatically performs common dependency cleanup operations:

- Removes duplicate dylib references.
- Removes references to missing non-weak dylibs.
- Preserves weak dylib references.

A straightforward option for automated dependency cleanup.

### 4. Repair

Performs automatic dependency cleanup followed by additional verification.

Operations include:
- Removing duplicate dylib references.
- Removing references to missing non-weak dylibs.
- Rescanning modified Mach-O binaries.
- Checking for remaining duplicate references.
- Checking for remaining missing non-weak references.
- Reporting verification errors.

**Verification matters:** The workflow fails if remaining dependency problems are detected during verification.

Repair focuses on cleaning and validating existing dependency references. It does not guarantee that every application crash or compatibility issue will be resolved.

### 5. Strip

Combines automatic dependency cleanup with selective removal of dylib references matching user-defined filename patterns.

Example patterns:

```text
Substrate.dylib,Substrate2.dylib,*Example*
```

When `delete_orphans` is enabled, dylib files that are no longer referenced after stripping are also removed.

**Warning:** Removing required libraries can break application functionality. Use this mode carefully and review the selected patterns before running the workflow.

## Dependency Handling

IPAbleach analyzes Mach-O dylib load commands and checks library references against common application bundle locations.

It recognizes common dependency path formats:

- `@rpath`
- `@loader_path`
- `@executable_path`
- Absolute system library paths

### Dependency Handling Rules

- Missing non-weak dylib references can be removed.
- Missing weak dylib references are preserved.
- System libraries under `/usr/lib` and `/System` are excluded from missing-library cleanup.

**Known limitation:** IPAbleach does not implement Apple's complete dynamic loader resolution behavior. In particular, not all possible `LC_RPATH` resolution scenarios are supported.

As a result, dependency resolution and verification are subject to the limitations of the current path-resolution implementation.

## Mach-O Support

IPAbleach supports scanning supported thin and universal Mach-O binaries throughout an iOS application bundle.

Scanned components include:

- Main application executables.
- Frameworks.
- Embedded dylibs.
- App extensions.

Malformed or unsupported Mach-O files may not be repairable.

## Code Signing

Modifying Mach-O load commands changes binary contents and invalidates existing code signatures.

When `remove_old_signature` is enabled, IPAbleach removes:

- `_CodeSignature` directories.
- `embedded.mobileprovision` files.

**Important:** The resulting IPA must be signed again before installation.

IPAbleach does not:
- Decrypt FairPlay-encrypted applications.
- Automatically re-sign IPA files.

## Limitations

IPAbleach is designed specifically for Mach-O dependency inspection and cleanup. It is not a universal iOS application repair tool.

Current limitations include:

- No FairPlay decryption.
- No automatic application re-signing.
- Incomplete `LC_RPATH` dynamic-loader resolution.
- No guarantee that every missing dependency can be safely removed.
- No repair support for arbitrary malformed Mach-O binaries.
- Dependency verification is limited by the existing path-resolution implementation.