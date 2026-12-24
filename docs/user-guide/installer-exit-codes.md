---
sidebar_position: 8
title: Installer Exit Codes
---

## Overview

The agent installer process returns an exit code that names the reason an install stopped. Code `0` means the install completed. Every other value names one failure stage, so a script or a deployment tool can react to the cause rather than to the text in the log.

Read the code from your shell after the installer exits.

```powershell
$proc = Start-Process -FilePath "$env:TEMP/ControlR.Agent.Installer.exe" -ArgumentList "install -s https://controlr.example.com -t <tenant-guid> -ks <key-secret> -ki <key-guid>" -Verb RunAs -Wait -PassThru
$proc.ExitCode
```

```bash
sudo ./ControlR.Agent.Installer install --server-uri https://controlr.example.com --tenant-id <tenant-guid> --installer-key-secret <key-secret> --installer-key-id <key-guid>
echo $?
```

The installer writes the same failure to the console and to its log file, with the server's reason text. See [Remote Logs](/docs/user-guide/device-access/remote-logs) for the log location.

## Codes

### Success and unclassified failure

| Code | Meaning |
|------|---------|
| 0 | The install completed. |
| 1 | Unclassified failure, including an unexpected exception. A command-line parse error also returns 1, so read the output when you need to tell the two apart. |

### Before the bundle is fetched

These run before anything on the target machine is changed.

| Code | Meaning |
|------|---------|
| 10 | The installer could not read the current bundle metadata from the server. Check the server URI, the network path, and that the server has a bundle published for the detected runtime. |
| 11 | The bundle the server offers belongs to a different brand or publisher than this installer binary. Nothing on the machine was changed. Use the installer that matches the server. |
| 12 | A brand migration was refused because the staged settings carry no device ID or no signing key. Nothing on the machine was changed. |
| 13 | The bundle download failed. |
| 14 | The downloaded bundle did not match the SHA-256 the server announced. |

### During the install

| Code | Meaning | Platforms |
|------|---------|-----------|
| 20 | Another installer is already running on this machine. | All |
| 21 | The installer was not elevated. Run it from an elevated shell or with `sudo`. | All |
| 22 | The agent service is registered to run from a directory that is not this install's directory and is not a layout this build can name. Nothing on the machine was changed. | Windows |
| 23 | The installer could not carry this install's settings to the new install path. | All |
| 24 | The existing agent service could not be stopped. | Windows |
| 25 | The existing agent or desktop client processes could not be stopped. | Windows |
| 26 | The bundle could not be extracted into the install directory. | All |

### Installer key refused

The installer registers the device on the server before it creates the service. A refusal in this group therefore leaves no service registered. See [Installer Keys](/docs/user-guide/installer-keys) for the key states behind these codes.

| Code | Meaning |
|------|---------|
| 30 | A key ID was supplied without a key secret. |
| 31 | The key ID does not name a key on the server. |
| 32 | The key secret does not match the key. |
| 33 | The key has been revoked. |
| 34 | The key has passed its expiration. |
| 35 | The key has no installs remaining. |
| 36 | The server refused the device for another reason. The log carries the server's reason text. |

### Service setup

| Code | Meaning | Platforms |
|------|---------|-----------|
| 40 | The agent service could not be registered. | Windows |
| 41 | An existing service registration could not be pointed at the new install path. | Windows |
| 42 | The agent service did not reach the running state after installation. | All |
| 43 | The install being replaced could not be stopped, which would leave two agents signing as one device. | All |
| 44 | The desktop client service of the install being replaced could not be stopped. | Linux |

## After a failure

When an install fails on a machine that already had an agent service registered, the installer tries to put the previous agent back so the device stays reachable. When no service was registered beforehand, the installer reports the failure and stops, and the exit code is the last thing it produces.

The installer may also copy itself to a temporary directory and run the install from there, because the install directory has to be replaced while the installer is running inside it. In that case the process you launched returns 0 as soon as it hands the work over, and the copy reports the real result in the log. Run the installer from a downloaded copy, as the [Deploy](/docs/user-guide/deploy) page scripts do, to read the code from the process that did the work.

## Next

- **[Deploy](/docs/user-guide/deploy)**: Generate install scripts and read the installer flags
- **[Installer Keys](/docs/user-guide/installer-keys)**: Key limits, expiration, and revocation
- **[Troubleshooting](/docs/admin/troubleshooting)**: Agent-side repair commands
