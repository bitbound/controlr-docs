---
sidebar_position: 1
title: Remote Control
---

## Overview

Remote Control streams and controls the screen of a remote desktop session from the browser. Screen frames, remote control commands, and events travel over a WebSocket relay hosted by the ControlR server. SignalR handles session setup and control actions outside the stream. The browser holds one end of that relay and the desktop client running in the target session holds the other. The agent does not carry the screen data. It checks the on-device permission, then hands the relay address to the desktop client over the agent's local IPC channel, and the desktop client opens its own connection. The desktop client performs the actual capture and input simulation. The device needs a logged-in graphical session for a desktop client to attach to.

Access requires the `device.remote-control.connect` permission. It gates the menu entry, the session list, and starting a session.

## Accessing Remote Control

1. Open the device in Device Access. On the [Dashboard](/docs/user-guide/dashboard), open that device's **Actions** menu and choose **Device Access**
2. Click **Remote Control** in the device access menu
3. Or go directly to `/device-access/remote-control?deviceId={id}`

## Desktop Session Select

The page lists the device's active desktop sessions as cards. This step runs on every supported platform (Windows, macOS, and Linux), not just Windows. Each card shows:

| Label | Description |
|-------|-------------|
| **Session ID:** | The operating-system session identifier |
| **Process ID:** | Process identifier of the session's host process |
| **Session Name:** | Session name (for example, a console or RDP session name) |
| **Session Type:** | Session type. Shown only for Windows devices |
| **User:** | User who owns the session |
| **Desktop:** | Desktop name. Shown only when the device reports one |

A card can carry a **"Permissions not granted."** warning when the session needs an in-session grant (such as the macOS screen recording permission) before streaming works. **"Request Now"** sends that request to the remote user.

On macOS the request can be refused on the device side, where the desktop client reports `Application restart required before Screen Recording permission can be requested.` The remote user has to quit the ControlR desktop client and open it again before the system prompt can appear. After the restart they grant it from the client, or in **System Settings > Privacy & Security > Screen Recording**. If the toggle in System Settings refuses to stick, follow the client's advice and remove the app with the **−** button in that pane, then add it again. The desktop client carries the screen stream, so restarting it interrupts any active remote-control session. Reconnect once the grant is in place.

Other controls on this step:

- **Connect** starts the stream for that session
- **Preview** shows a snapshot before connecting. It requires the separate `device.desktop-preview.read` permission, and the button is hidden entirely when the server disables desktop previews
- **Refresh Sessions** reloads the list
- **Start View Only** connects without sending input

## Controls

### Toolbar

The active-session toolbar has four popovers, **View**, **Input**, **Quality**, and **Extras**, plus two icon buttons, **Toggle Fullscreen** and **Close Connection** (the disconnect button).

| Action | How |
|--------|-----|
| Zoom in / out | Ctrl + Shift + Mouse Wheel Up / Down. Fit and Stretch switch to Scale when you scroll-zoom |
| Set an exact scale | The **Scale Level** slider in the **View** popover |
| Full screen | **Toggle Fullscreen** |
| Disconnect | **Close Connection** |

The **Input** popover holds **View Only**, **Block User Input** (Windows devices, requires `device.remote-control.block-input`), the clipboard buttons **Send Clipboard**, **Receive Clipboard**, and **Type Clipboard** (gated by `device.clipboard.write` and `device.clipboard.read`), **Ctrl+Alt+Del**, and a per-session **Keyboard Input Mode** picker. The **View** popover holds the view mode, scale, an **Auto Pan** option that follows the remote cursor, a display picker, and a **Privacy Screen** toggle that blacks out the physical display while the stream stays visible (Windows only).

The **Extras** popover holds a **Metrics** switch, plus a per-session **DirectX** switch that appears only for Windows devices. The metrics overlay draws measured numbers over the picture: **Mbps In**, **Mbps Out**, **FPS**, the capture **Mode**, **Current Quality**, and **Latency** in milliseconds. This is where you look to see what a bandwidth cap or an auto-quality threshold actually did to a live session.

### Mobile / Touch Devices

| Gesture | Action |
|---------|--------|
| Pinch | Zoom. Two fingers pan while zoomed |
| Tap | Left-click |
| Double-tap | Double-click |
| Tap and hold | Right-click |
| Tap and hold, then drag | Left click-and-drag |
| One-finger drag (Scale mode) | Pan |

Touch mode also adds two toolbar toggles: **Scroll Mode**, which turns one-finger drags into scroll-wheel events, and **Virtual Keyboard**. The **Input** menu also gains a strip of system keys on phones. See [Capture System Shortcuts in Fullscreen](#capture-system-shortcuts-in-fullscreen).

## Settings

Defaults are configured in **Settings** (`/settings`). Most can also be changed for the current session from the **View**, **Input**, **Quality**, and **Extras** popovers.

### Default View Mode

| Mode | Description |
|------|-------------|
| **Fit** | Scale to fit the browser window, maintaining aspect ratio |
| **Stretch** | Scale to fill the browser window (may distort aspect ratio) |
| **Scale** | Fixed scale percentage, adjustable with the **Scale Level** slider |

### Quality Settings

| Setting | Description |
|---------|-------------|
| **Enable auto quality** | Adjust quality automatically based on the sender's measured outbound bandwidth. Off by default |
| **Manual Quality** | Fixed quality level from 1 to 100 (default 75) used while auto quality is off |
| **Auto Quality Maximum** / **Auto Quality Minimum** | Quality bounds used by auto mode |
| **Auto Quality Lower Threshold** / **Auto Quality Upper Threshold** | Bandwidth points (Mbps) where auto mode starts dropping quality and bottoms out |
| **Enable Max Mbps** / **Max Mbps** | Hard outbound bandwidth cap. While measured bandwidth is above the cap, capture pauses on the remote end and resumes when it falls back |

### Capture Settings

| Setting | Description |
|---------|--------|
| **Capture cursor** | Include the remote cursor in the stream. Off by default |
| **Enable DirectX** | Use DirectX capture for better performance. On by default. Applies only on Windows devices. Other platforms ignore it |

### Encoding

**Encoding Format** selects **WebP** (better compression, slower to encode) or **JPEG** (more bandwidth, faster to encode). JPEG is the default.

## Connection States

| State | Description |
|-------|-------------|
| **Loading** | Fetching desktop sessions or starting a session |
| **Alert** | An error or warning occurred, with a **Reload** button |
| **Session Select** | Waiting for you to select a desktop session |
| **Active** | The session is streaming |
| **Reconnecting** | Retrying after a lost connection. Automatic reconnect re-uses the session when there is exactly one on the device |
| **Unsupported OS** | The device platform is not Windows, macOS, or Linux |

## Keyboard Input Modes

Keyboard input can be configured as a default in Settings under **Default Keyboard Input Mode** and per session in the **Input** popover.

| Mode | Description |
|------|-------------|
| **Auto** | Types the logical character for text input while keeping physical-style handling for commands, navigation keys, and modifiers |
| **Physical** | Simulates the same physical key position on the remote machine, regardless of keyboard layout |
| **Virtual** | Prefers the logical key or character value, so pressing a key types that same character regardless of the remote layout |

## Capture System Shortcuts in Fullscreen

Keys with system meaning, such as Win and Alt+Tab, act on your own computer by default even while a session is fullscreen. The **Fullscreen System Shortcuts** setting on the Settings page turns this around. It is off by default. While a session is fullscreen with the setting on, those keys go to the remote device instead. Hold Esc to leave fullscreen. The capture needs a Chromium-based browser such as Chrome or Edge. Each session can turn the capture off from the **Input** menu, and that choice does not change the saved setting.

On phones, the **Input** menu also has a system keys strip. Toggle buttons hold modifiers such as Win, Ctrl, Alt, and AltGr without sending anything. Quick buttons send Del, Esc, and Tab. Pressing another key sends the whole combination and releases every held modifier. Tapping a toggle and then releasing it sends that key on its own. The available modifiers depend on the remote device's operating system.

### Microsoft Edge may block the page

Locking the keyboard while fullscreen is also something scam sites do, so the Microsoft Edge scareware blocker can flag a ControlR server, block the page, or show a scam warning. An admin can exempt the server by adding its address to the `ScarewareBlockerAllowListDomains` enterprise policy. The related policies are `ScarewareBlockerProtectionEnabled`, which turns the blocker on or off, `ScarewareBlockerBlocksDetectedSitesEnabled`, which blocks sites the blocker flags, and `ScarewareBlockerSendDetectedSitesToSmartScreenEnabled`, which reports flagged sites to SmartScreen and is off by default. The policies need Edge 142 or newer on Windows or macOS.

## Server Notifications

Remote users are notified when a session starts. The user preference is the **Notify users when a remote control session starts** checkbox on the Settings page, on by default. The tenant setting `notify-user-on-session-start` (configurable at `/tenant-settings`, with options "Use individual account setting", "Always notify users", and "Never notify users") overrides it. The server resolves the effective value when the session starts, so a tenant enforcement always wins.

## Invoke Ctrl+Alt+Del (Windows)

The **Ctrl+Alt+Del** button sits under "Security" in the **Input** popover. It renders only for Windows devices and only when you hold the `device.ctrl-alt-del.send` permission. This is useful for signing into a locked session or reaching the security screen.

## Permissions

| Permission code | Gates |
|-----------------|-------|
| `device.remote-control.connect` | Menu entry, session list, and session start |
| `device.remote-control.interact` (reported by the server, but the browser UI does not hide input controls for it today) | The mouse, keyboard, wheel, and typed-text controls in the **Input** popover |
| `device.desktop-preview.read` | The **Preview** button on session cards |
| `device.remote-control.block-input` | The **Block User Input** toggle (Windows only) |
| `device.remote-control.privacy-screen` | The **Privacy Screen** switch in the **View** popover (Windows only) |
| `device.ctrl-alt-del.send` | The **Ctrl+Alt+Del** button (Windows only) |
| `device.clipboard.read` / `device.clipboard.write` | Receiving / sending and typing clipboard content |

Permission checks run at two layers. The viewer app asks the server for your effective permission set on the device and offers only the controls you hold: the input controls need `device.remote-control.interact`, the clipboard buttons need `device.clipboard.write` and `device.clipboard.read`, the block-input toggle needs `device.remote-control.block-input`, and the privacy-screen toggle needs `device.remote-control.privacy-screen`. The server checks the session itself: opening a session needs `device.remote-control.connect` on the device, and a refused attempt is written to the server log at critical level.

Within a started session, commands that ride the remote-control stream (input, clipboard, block-input and privacy-screen toggles, keyframe requests, capture-setting changes, and session close) travel over the WebSocket relay, which pairs the two sockets and forwards bytes without evaluating permissions per command. The server gates that traffic at session start today, and per-command server-side enforcement is planned. Actions that travel over the SignalR hub instead of the stream are checked on the server on every call: the **Ctrl+Alt+Del** invocation against `device.ctrl-alt-del.send`, and terminal input, chat, and file operations against their own permissions.

## VNC Relay

Devices that run a VNC server can also be controlled through the VNC Relay feature. See [VNC Relay](/docs/user-guide/device-access/vnc-relay) for details.
