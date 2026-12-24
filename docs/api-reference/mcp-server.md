---
sidebar_position: 6
title: MCP Server
---

## Overview

The MCP server lets AI assistants work with ControlR. It is a stdio [Model Context Protocol](https://modelcontextprotocol.io) server that exposes remote-device operations as tools: device search and inventory, desktop preview thumbnails, device logs, the device file system, and PowerShell execution on a device.

It runs in its own process next to your MCP client, such as a coding agent or a desktop assistant, and talks to your server through the standard REST API with a personal access token. It is not part of the ControlR server or the web UI, and nothing about your environment is baked into it.

## Installation

The tool is published on NuGet as `ControlR.Mcp` and installs as a .NET global tool. It needs the .NET 10 runtime.

```bash
dotnet tool install --global ControlR.Mcp
```

That puts the `controlr-mcp` command on your PATH. Update it with `dotnet tool update --global ControlR.Mcp`.

### Running Without Installing

An MCP client can also run the package straight from NuGet each time it starts, so nothing is installed on the machine. The .NET SDK ships `dnx` for this, which is shorthand for `dotnet tool exec`. This path needs the .NET SDK, version 10.0.100 or later, in place of the runtime alone.

```bash
dnx ControlR.Mcp
```

Each start resolves the latest published version against your NuGet feeds and downloads it into the NuGet cache if it is not already there. A newer published version is picked up on the next start, where an installed tool stays on its version until you update it. Pin a version with `ControlR.Mcp@0.31.55`, and add `--prerelease` to pick up a pre-release build.

From the .NET 11 SDK onward, pass `-y` to accept the prompt that asks before a package is downloaded and run. A client starts the server unattended, so it cannot answer that prompt.

```bash
dnx -y ControlR.Mcp
```

`-y` does not exist on the .NET 10 SDK, so leave it out there.

## Configuration

Three environment variables, all required. The server exits at startup with a message naming the missing one if any is absent or blank.

| Variable | Meaning |
| --- | --- |
| `CONTROLR_BASE_URL` | Your server's root URL, e.g. `https://controlr.example.com`. A path base is not supported |
| `CONTROLR_PAT` | A ControlR personal access token, sent as the `x-personal-token` header on every request |
| `CONTROLR_TENANT_ID` | The tenant that owns the devices, sent as `tenantId` on every tenant-scoped call, except `search_devices`, `get_device`, and `get_desktop_sessions` |

The token is never written to the log, never returned in a tool result, and never included in failure text. No tool takes a tenant id as input; the server sends the configured value on every device-scoped call.

## Registering With an MCP Client

MCP clients that speak stdio take the same server block. This is the shape for Qwen Code (`~/.qwen/settings.json`) and Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "controlr": {
      "command": "controlr-mcp",
      "env": {
        "CONTROLR_BASE_URL": "https://controlr.example.com",
        "CONTROLR_PAT": "your-personal-access-token",
        "CONTROLR_TENANT_ID": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    }
  }
}
```

If a tool-host install answers `You must install .NET to run this application`, the apphost could not find the runtime through the machine's installed-location file. Add `"DOTNET_ROOT": "<sdk root>"`, for example `/opt/dotnet`, to the `env` block.

If you did not install the tool, register `dnx` as the command and pass the package as an argument.

```json
{
  "mcpServers": {
    "controlr": {
      "command": "dnx",
      "args": ["-y", "ControlR.Mcp"],
      "env": {
        "CONTROLR_BASE_URL": "https://controlr.example.com",
        "CONTROLR_PAT": "your-personal-access-token",
        "CONTROLR_TENANT_ID": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    }
  }
}
```

Drop `-y` from `args` on the .NET 10 SDK.

## Tools

Each row lists the ControlR permission the server checks for that operation. These are account permissions, not the permissions inside a remote device. A missing permission usually surfaces as a 403, which the tool returns as a failed result.

| Tool | Required permission |
| --- | --- |
| `search_devices` | `device.read` across the devices your account can access |
| `get_device` | `device.read` |
| `get_desktop_sessions` | `device.read` |
| `get_desktop_preview` | `device.desktop-preview.read` |
| `list_device_logs` | `device.logs.read` |
| `get_device_log_contents` | `device.logs.read` |
| `get_directory_contents` | `device.file-system.read` |
| `get_subdirectories` | `device.file-system.read` |
| `get_root_drives` | `device.file-system.read` |
| `get_path_segments` | `device.file-system.read` |
| `validate_path` | `device.file-system.read` |
| `create_directory` | `device.file-system.write` |
| `delete_path` | `device.file-system.delete` |
| `download_file` | `device.file-system.transfer-download` |
| `download_archive` | `device.file-system.transfer-download` |
| `upload_file` | `device.file-system.transfer-upload` |
| `exec_pwsh` | `device.script.execute` |

Three tools answer a missing `device.read` permission differently. `get_device` and `get_desktop_sessions` answer 404, because the device endpoint returns not-found when its read check fails, so a 404 there does not prove the device is absent. `search_devices` does not fail at all. The search filters to the devices the token can reach, so a token without `device.read` gets an empty page rather than an error.

`device.script.execute` belongs to the experimental [scripting feature](/docs/configuration#experimental-features). The server hides it from the assignable permission list while the feature flag is off, so grant it through the API or enable the feature first. The endpoint evaluates the permission either way.

## exec_pwsh

`exec_pwsh` runs one PowerShell command on a connected device and returns `exitCode`, `stdout`, `stdoutTruncated`, `stderr`, `stderrTruncated`, and `timedOut`.

A command that runs and reports errors is a successful call, so read `exitCode` and `stderr` instead of treating the result as a failure. `timeoutSeconds` is between 1 and 300. A command stopped for outliving it comes back with `timedOut` set and `exitCode` `-1`. `stdout` also carries host output such as `Write-Host` and `Write-Information`. A stream too long to return keeps its beginning and its end with its truncation flag set.

## Logging

The stdio transport owns stdout for JSON-RPC, so all logging goes to stderr and to a daily file:

| Platform | Log file |
| --- | --- |
| Windows | `%LOCALAPPDATA%\controlr-mcp\logs\controlr-mcp-{date}.log` |
| Linux | `~/.local/share/controlr-mcp/logs/controlr-mcp-{date}.log` |
| macOS | `~/Library/Application Support/controlr-mcp/logs/controlr-mcp-{date}.log` |

The file holds the startup line, the SignalR connection lifecycle, and failures. It is not a request trail. A successful call leaves no record. If the log directory cannot be created the server still runs, logging to stderr only.

While the server is up it holds a long-lived SignalR connection to the viewer hub with the same personal access token. The PAT user shows as online in the server's statistics for as long as that connection is up.

## Next

- **[API Endpoints](/docs/api-reference/endpoints)**: The REST surface the MCP server calls
- **[Personal Access Tokens](/docs/user-guide/personal-access-tokens)**: Create the token it authenticates with