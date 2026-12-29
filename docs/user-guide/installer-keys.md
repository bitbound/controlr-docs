---
sidebar_position: 7
title: Installer Keys
---

## Overview

Installer keys are access tokens used during agent installation. The installer registers the device with the ControlR server at install time, and the server validates the key before it creates the device record. Use keys to control which machines can register as agents.

The server stores only a one-way hash of the key secret. The secret is shown once, at creation, and cannot be retrieved afterwards.

Keys are created on the [Deploy](/docs/user-guide/deploy) page or on the [Installer Keys](/docs/user-guide/installer-keys) page itself. The page lists every key you can read, shows its state and usage, and lets you rename, revoke, restore, or delete it.

## Accessing Installer Keys

The **Installer Keys** link in the sidebar appears when you hold `installer-key.self.read` or `installer-key.others.read`. The page itself is gated on the same pair. Creating a key requires `installer-key.self.write`. Renaming, revoking, restoring, and deleting require `installer-key.self.write` for your own keys, or `installer-key.others.write` for any key in the tenant. Generating a key from the Deploy page requires `installer-key.self.write` in addition to the `agent.install` permission the Deploy page itself needs.

## Creating a Key

1. On the Installer Keys page, click **Create Key**. The same form appears in the **Create New Key** tab of the Deploy page.
2. Optionally enter a **Friendly Name (Optional)**
3. Under **Key Limits**, decide what bounds the key. A key with no limit installs devices until it is revoked.
   - Check **Limit the number of installs** and enter **Total installs allowed** (minimum 1) to cap the key at a number of devices.
   - Check **Limit the key lifetime** and set **Expiration Date** and **Expiration Time** to end the key at a moment.
4. Under **Revocation Policy**, pick what a revocation does beyond stopping new installs. Each checkbox is explained in [Revoking a Key](#revoking-a-key).
5. Click **Generate Key**

The new secret appears in the **Installer Key Secret** field with a copy button. Copy and store it now. The page warns that the key is not stored in the database in a reversible way and cannot be retrieved later.

A key with an install limit, an expiration, or both is a limited key. A key with neither is persistent. The two behave identically until a limit closes: a limited key then stops accepting installs, while a persistent key never does.

### Reusing an Existing Key

The Deploy page also has a **Use Existing Key** tab. Pick the key from the **Select Key** list and type its secret into the **Key Secret** field, then click **Use Key**. Each list entry shows the key's name or "Unnamed Key", its limits, and its id. This only works for keys whose secret you saved earlier, because the server never shows a secret again.

## Listing Keys

The grid shows these columns:

| Column | Description |
|--------|-------------|
| **Key Id** | Unique GUID for the key |
| **Friendly Name** | Optional name assigned at creation or by rename |
| **Created By** | User name of the user who created the key |
| **Status** | Active, Expired, Exhausted, Revoked, or Auto-Uninstalls. Revoked statuses carry the revocation reason |
| **Policy** | Chips for the key's revocation policies: B, U, and R. The legend above the grid explains each letter |
| **Allowed Uses** | Install limit, for limited keys |
| **Times Used** | Lifetime count of installs claimed by the key. Re-enrollments add usage rows without adding to this count |
| **Expiration** | Expiration timestamp, where the key has one |
| **Created** | When the key was created |

Two rules decide which keys reach the list:

- Without `installer-key.others.read` you see only the keys you created. Server service accounts see all keys.
- Every key you can read stays on the list, including expired, exhausted, and revoked ones. Keys are retained indefinitely so that a revocation can still reach the devices a revoked key installed. The one exception is a key created with the **Remove the key** policy, which the server deletes the next time it checks the key after the key expires or runs out of uses, as long as no device references it.

A search box filters the grid by any field, and a refresh button reloads it.

## Revoking a Key

Open the row's Actions menu and choose **Revoke**, then pick a reason: **Retired**, **Compromised**, or **Other**. Revoking always stops the key from installing any more agents. What happens to the agents already installed with the key depends on the key's revocation policy and the reason you pick:

- **Retired** or **Other**: installed agents keep running. The key only stops new installs.
- **Compromised**: installed agents are uninstalled. Online devices uninstall immediately, and offline devices uninstall the next time they check in.
- A key created with **Block device sign-in when revoked** refuses its installed agents at their next connection, whatever the reason.
- A key created with **Uninstall its agents when revoked** uninstalls its agents on every revocation, whatever the reason.

A revocation can be escalated: revoking an already revoked key with the **Compromised** reason commands the uninstall the first revocation could not. The original revocation time stands as the record of when the key stopped working.

The installer log and the device registration response say why an install was refused: `Key has been revoked`, `Key has been revoked and its agents are being uninstalled`, `Key has no allowed installs remaining`, or `Key has expired`.

Devices installed with a key before v0.31.54.0 are not linked to it, so revoking such a key reaches none of them. Reinstalling those devices with a valid key is the only way to bring them under revocation.

## Restoring a Key

A revoked key can be restored from the row's Actions menu (**Restore**), which clears the revocation and lets the key install again. Restore is unavailable when the revocation commanded an uninstall, because uninstall commands cannot be recalled, and when the key has expired or run out of uses, because a dead key would only be revoked again. Delete such a key instead.

## Renaming a Key

Open the row's Actions menu and choose **Rename**. Enter the new name in the **Rename Key** dialog. Names are limited to 1 to 100 characters by the server.

## Viewing Usage History

Open the row's Actions menu and choose **Show Usages**. Each installation that used the key is recorded with:

- **Device ID**
- **Device Name** and **Alias**, current for a device that still exists and the ones it had when it enrolled for a device that was deleted
- **Timestamp**
- **Remote IP**

The dialog pages through history, 50 rows per page. It has no search control. Usage history is visible only to the user who created the key, or to holders of `installer-key.others.read`.

## Deleting a Key

Delete keys from the row's Actions menu (**Delete**, with a **Confirm Delete** prompt). Deletion requires `installer-key.self.write`, or `installer-key.others.write` to delete another user's key.

A key that has devices linked to it cannot be deleted. The menu item explains the block, for example "Key is in use by 3 devices. Revoke it instead." Revoke the key to stop it installing anything new, then delete devices if you need the row gone. Deleting a device removes its link and can free the key for deletion.

Deleting a key removes the key. Its usage history becomes unreachable, and the retention job purges the orphaned records on the usual schedule. Deleting a key does **not** affect already-installed agents. It only prevents new registrations with that key.

## Using Installer Keys

The installer registers the device on the server only when the command includes an installer key id. The server validates the key id and secret together before it creates anything.

```bash
sudo ./ControlR.Agent.Installer install \
  --server-uri https://your-server.example.com \
  --tenant-id <tenant-guid> \
  --installer-key-id <key-guid> \
  --installer-key-secret <key-secret>
```

Both flags are optional to the installer itself, but passing `--installer-key-secret` without `--installer-key-id` skips the registration step entirely. The agent software installs and starts, and no device appears on the server. Scripts generated by the Deploy page always include both.

A device that already holds a seat on a key skips the key's limits when the installer runs again on that machine, so re-running the installer on an installed device is not refused by a spent or expired key.

A refused install exits with a code that names which limit closed, rather than a single generic failure. Revoked, expired, and exhausted keys each have their own code. See [Installer Exit Codes](/docs/user-guide/installer-exit-codes#installer-key-refused).

## Self-Registration Without a Key

A development-only server option does not make keys optional at install time. The device registration endpoint the installer calls always requires a valid key, whatever that option is set to.

The option affects only the agent connection path. When enabled, an agent the server does not know can create its own device record when it connects, without presenting any key. When the agent supplies no tenant, this fallback works only on servers with exactly one tenant, and the device lands in that tenant. The server ignores any tenant supplied by the agent, assigns the sole tenant, and refuses self-bootstrap on a multi-tenant server. The option is `DeveloperOptions:AllowAgentsToSelfBootstrap`. With the option disabled, connections from unknown devices are rejected. The option is listed in the [Configuration reference](/docs/configuration).

## Key History Retention

Installer key usage history is kept for 90 days by default. An operator can change the period, or keep history indefinitely, in the server's configuration. A background job prunes older usage records every 8 hours. The install count on the key itself is kept for the life of the key, so Times Used stays correct even after old usage rows are pruned. Deleting a key does not purge its usage records immediately; the retention period governs them the same as any other record.

## Next

- **[Deploy](/docs/user-guide/deploy)**: Generate install scripts
- **[Installer Exit Codes](/docs/user-guide/installer-exit-codes)**: Read the result of an install
- **[Installation](/docs/installation)**: Complete installation guide