---
sidebar_position: 2
title: Installation
---

Install ControlR using Docker Compose.

Prerequisites are listed in the [Getting Started guide](/docs/getting-started).

## Verify the image signature

Published `bitbound/controlr` images are signed keylessly with Sigstore cosign. The signing identity is the GitHub Actions OIDC token for the `publish-docker.yml` workflow, so no private key is stored. Install cosign from [sigstore/cosign releases](https://github.com/sigstore/cosign/releases), then verify the tag you are about to pull before the first `docker compose up`:

```bash
cosign verify --certificate-identity-regexp '^https://github.com/bitbound/ControlR-dev/.github/workflows/publish-docker.yml@refs/(heads|tags)/.*$' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' bitbound/controlr:latest
```

Replace `latest` with the version tag you intend to pin when you pin one. A successful check proves the image was built and published by this project's `publish-docker.yml` workflow and matches the digest that workflow signed. It does not prove the software is safe. Images published before signing was added will not verify.

## Quick Start

### Using Environment Variables

The Compose file requires three values, each declared with `${VAR:?error}` so Compose stops before creating any container when one is missing: `ControlR_POSTGRES_USER`, `ControlR_POSTGRES_PASSWORD`, and `ControlR_ASPIRE_BROWSER_TOKEN`.

The public base URL is not one of those three. It is a separate literal in the Compose file, the empty `x-public-base-url` anchor, and the `.env` file does not fill it. To set it, edit that anchor in the downloaded file. It must be the HTTPS URL users will use to reach ControlR, not the local port, the container name, or the Aspire dashboard URL. While it stays empty, the actions that need an outbound email link refuse.

Put the three required values in a file named `.env` in the same directory as the Compose file. Do not put them in front of `sudo`. `sudo` rebuilds a minimal environment (`env_reset` is sudo's own default), so a variable you set on the `sudo` command line never reaches Compose and the run dies with an interpolation error. Compose reads `.env` itself, which survives the change of user.

```bash
wget https://raw.githubusercontent.com/bitbound/ControlR/main/docker-compose/docker-compose.yml

cat > .env <<'EOF'
ControlR_POSTGRES_USER=controlr_admin
# Replace both values below with unique random strings.
ControlR_POSTGRES_PASSWORD=replace-with-a-strong-random-password
ControlR_ASPIRE_BROWSER_TOKEN=replace-with-a-strong-random-token
EOF
chmod 600 .env

sudo docker compose up -d
```

The two `replace-with-...` values are examples, not values you can use as written. Generate replacements with `openssl rand -hex 32`, then put one generated value on each line.

Before the first `up`, open the Compose file and set the public URL on the `x-public-base-url` anchor, replacing its empty string, for example `x-public-base-url: &publicBaseUrl "https://controlr.example.com"`.

Drop `sudo` if your user is already in the `docker` group.

Three containers come up:

| Container | Image | Ports |
|-----------|-------|-------|
| `controlr` | `bitbound/controlr:latest` | host `5120` mapped to container `8080` |
| `postgres` | `postgres:18` | `5432`, internal network only |
| `aspire` | `mcr.microsoft.com/aspire/dashboard:latest` | host `18888` |

`ASPNETCORE_HTTP_PORTS` is `8080` inside the container. To serve a different host port, change the left side of the port mapping in the Compose file. Changing that variable moves the port inside the container and breaks the mapping.

The server applies database migrations at startup. There is nothing to run by hand. Compose does not wait for Postgres to report ready, so on a clean first start the `controlr` container can exit once with a database connection error. Its `restart: unless-stopped` policy starts it again and it comes up. Run `docker compose ps` until `controlr` stays running.

Releases from v0.28.x onward publish `bitbound/controlr` as a multi-arch manifest for `linux/amd64` and `linux/arm64`, and carry a `server-linux-arm64.zip` archive alongside the AMD64 one. Older tags are `linux/amd64` only. On an ARM host, check the manifest for the tag you intend to run, or the assets of the release you are installing, before you commit to either route.

### Using Docker Secrets

For deployments that keep credentials out of environment variables:

```bash
wget -O docker-compose-secrets.yml \
  https://raw.githubusercontent.com/bitbound/ControlR/main/docker-compose/docker-compose-secrets.yml
```

That file sets `ControlR_AppOptions__EnableDockerSecrets` to `true`. The app then loads every file in `/run/secrets` as configuration, using the file name as the key. Keys are matched after the `ControlR_` prefix is stripped from environment variables, so the secret file `POSTGRES_USER` fills the same setting as `ControlR_POSTGRES_USER`, and `Bootstrap__AdminPassword` fills the same setting as `ControlR_Bootstrap__AdminPassword`. The directory is not optional. With the flag on and `/run/secrets` absent, the app throws during configuration and never starts. The public URL is not a secret, and it is not a `${VAR:?error}` value either. Set it the same way as the variables file: edit the `x-public-base-url` anchor in the secrets Compose file.

The shipped file has a startup bug you need to work around before the first run. It mounts six `Bootstrap__*` secrets into the container while every matching entry in the service's `environment:` block stays commented out. Two separate faults follow. Each bootstrap routine rejects a half-configured set, so an admin password with no admin email, or a service-account token with no account name, is an error rather than a skip. And three of the mounted names hold identifiers that have to parse as GUIDs, so placeholder content in those files is refused while configuration loads. Either fault stops the container at startup, and the restart policy brings it back again and again.

Remove all six names from the service's `secrets:` list and from the top-level `secrets:` map at the bottom of the file:

- `Bootstrap__AdminPassword`
- `Bootstrap__AdminPatSecret`
- `Bootstrap__AdminPatTokenId`
- `Bootstrap__ServerServiceAccountId`
- `Bootstrap__ServerServiceAccountTokenId`
- `Bootstrap__ServerServiceAccountTokenSecret`

With none of them mounted, both bootstrap routines log a skip during startup and the server comes up.

If you do want those accounts created on first startup, keep the mounts and set `ControlR_Bootstrap__AdminEmail`, plus `ControlR_Bootstrap__ServerServiceAccountName` for the service account. The identifier files then need real GUIDs. `bootstrap-admin-pat-token-id`, `bootstrap-server-service-account-id`, and `bootstrap-server-service-account-token-id` each hold one, and a placeholder in any of them stops the server at startup with a message naming the key it could not convert.

`AppOptions__SmtpPassword`, `AppOptions__GitHubClientSecret`, `AppOptions__MicrosoftClientSecret`, and `Oidc__ClientSecret` are mounted in the `controlr` service. Their files still have to exist.

The Compose file declares its secret files under `./example-secrets/`, so create the directory and every file the top-level map points at. Compose resolves every declared secret file, whether or not a service mounts it, so a missing file stops the whole stack. Keep the Compose file and `example-secrets/` in the same directory and run the commands from there, because those paths resolve relative to the project directory.

```bash
mkdir -p example-secrets

# One raw value per file. A name you leave unmounted can hold a placeholder.
# A name you keep mounted needs a real value, including a GUID for the three identifier files.
for name in \
  postgres_user postgres_password postgres_db \
  aspire-dashboard-browser-token \
  data-protection-cert-base64 data-protection-cert-password \
  bootstrap-admin-password bootstrap-admin-pat-secret bootstrap-admin-pat-token-id \
  bootstrap-server-service-account-id bootstrap-server-service-account-token-id \
  bootstrap-server-service-account-token-secret \
  smtp-password github-client-secret microsoft-client-secret oidc-client-secret
do
  [ -s "example-secrets/$name" ] || printf 'replace-me\n' > "example-secrets/$name"
done

chmod 600 example-secrets/*

sudo docker compose -f docker-compose-secrets.yml up -d
```

The Postgres names are read twice, once by the `postgres` service through `POSTGRES_USER_FILE` and once by the app through the mounted secret, so leaving the three of them at the same placeholder still lines up. The official Postgres image supports `_FILE` for `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, and `POSTGRES_INITDB_ARGS`, which is what that service relies on. Give those three real values before exposing the server. `data-protection-cert-base64` is only decoded when `ControlR_KeyProtectionOptions__EncryptKeys` is `true`, which the shipped file leaves `false`, so a placeholder there is inert.

The Docker Secrets file has no `${VAR:?error}` values, so nothing has to be in `.env`. Its secret values come from files, and you set the public URL on the `x-public-base-url` anchor in the file.

## First Sign-In

With the shipped defaults, the registration form is available while the server has no users. The account you create first becomes server administrator and administrator of the first tenant. Registration closes as soon as that account exists. Set `ControlR_AppOptions__EnablePublicRegistration` to `true` to keep it open.

The shipped Compose file sets `ControlR_AppOptions__RequireUserEmailConfirmation` to `true`, which differs from the application default of `false`. The first account is confirmed automatically, so you do not need SMTP to sign in the first time. Later accounts created through open registration need working SMTP settings. Do not set `ControlR_AppOptions__DisableEmailSending` to `true` while email confirmation is required. User creation throws in that combination.

## Verify Installation

```bash
curl http://127.0.0.1:5120/health
```

The response body is `Healthy`. The endpoint is anonymous and answers only after startup finishes.

To confirm the running build:

```bash
curl http://127.0.0.1:5120/api/v1/version/server
curl http://127.0.0.1:5120/api/v1/version/agent
```

Both are anonymous. The agent route reports the version of the agent bundle this server serves.

The web interface answers at `http://your-server:5120`. Treat that address as a local check rather than a deployment. ControlR does not support exposing that port to the internet, because the server listens on plain HTTP and has no edge protection of its own. Publish it through a reverse proxy, which gives you HTTPS and passes real client addresses through to the server.

Read [Reverse Proxy](/docs/admin/reverse-proxy) before you connect devices, and name your proxy in the trusted-proxy settings there. Several features depend on forwarded headers being trusted, and a proxy that is not in that list makes every device look like it connects from the proxy address.

## Installing the Agent

The agent is built and shipped for five runtimes: `win-x64`, `win-x86`, `linux-x64`, `osx-arm64`, and `osx-x64`. There is no `linux-arm64` agent. The binaries are self-contained single files, so a device does not need the .NET runtime installed.

Installers are downloaded from your own server. They are baked into the server image under `/downloads/<runtime>/`, and that path is served anonymously.

### One-Click Deploy (Recommended)

The **Deploy** page generates the install command for each runtime.

1. Create an installer key or select an existing one. A key with no limit set installs devices until it is revoked. Check **Limit the number of installs** to cap it at a number of devices, and check **Limit the key lifetime** to end it at a moment. See [Installer Keys](/docs/user-guide/installer-keys).
2. The secret is shown when the key is created. Save it there if you plan to reuse the key, since the key list does not show it again.
3. Pick the target platform tab. The tabs are **Windows x64**, **Windows x86**, **Mac Apple Silicon**, **Mac Intel**, and **Linux**.
4. Optionally add device tags and a customer.
5. Copy the generated command using the copy icon on the script field and run it on the target device.

The generated command always fills in `-s`, `-t`, `-ki`, and `-ks`. It includes `-i` by default, using the deployment instance ID or the server host. It adds `-d`, `-c`, and `-g` when you set them.

### Manual Installation

The generated scripts are the reference for what a manual install does. These are the same commands with only the required arguments. Everything else is listed under [Installer Arguments](#installer-arguments-reference).

Before you run any of them, get the tenant GUID from the read-only **Your Tenant ID** field on the [Settings](/docs/user-guide/settings) page. The copy icon at the end of that field puts it on your clipboard.

Note that the commands below omit `--installer-key-id` (`-ki`) and `--installer-key-secret` (`-ks`). Under the shipped defaults an agent installed without those two registers nothing, so the software lands and no device appears. Add both when you want the device on the server. See [Device Registration](#device-registration) for the exact rules and [Installer Keys](/docs/user-guide/installer-keys) to create a key.

#### Linux

```bash
sudo rm -f /tmp/ControlR.Agent.Installer
sudo curl -o /tmp/ControlR.Agent.Installer https://your-server.example.com/downloads/linux-x64/ControlR.Agent.Installer
sudo chmod +x /tmp/ControlR.Agent.Installer
sudo /tmp/ControlR.Agent.Installer install \
  -s https://your-server.example.com \
  -t <your-tenant-guid>
```

To uninstall:

```bash
sudo /tmp/ControlR.Agent.Installer uninstall
```

Add `-i <instance-id>` to both commands when you want a second agent on the same machine.

#### macOS

```bash
sudo rm -f /tmp/ControlR.Agent.Installer
sudo curl -o /tmp/ControlR.Agent.Installer https://your-server.example.com/downloads/osx-arm64/ControlR.Agent.Installer
sudo chmod +x /tmp/ControlR.Agent.Installer
sudo /tmp/ControlR.Agent.Installer install \
  -s https://your-server.example.com \
  -t <your-tenant-guid>
```

Use the `osx-x64` path on an Intel Mac. Everything else is identical.

To uninstall:

```bash
sudo /tmp/ControlR.Agent.Installer uninstall
```

#### Windows

Download and run the installer. This is the generated command with the optional arguments removed, and it elevates through a UAC prompt.

```powershell
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest `
  -Uri "https://your-server.example.com/downloads/win-x64/ControlR.Agent.Installer.exe" `
  -OutFile "$env:TEMP\ControlR.Agent.Installer.exe" `
  -UseBasicParsing

Start-Process `
  -FilePath "$env:TEMP\ControlR.Agent.Installer.exe" `
  -ArgumentList "install -s https://your-server.example.com -t <your-tenant-guid>" `
  -Verb RunAs
```

You can also run the executable directly from a PowerShell window opened as administrator. The installer refuses to run unelevated either way.

To uninstall, from an elevated PowerShell:

```powershell
& "$env:TEMP\ControlR.Agent.Installer.exe" uninstall
```

Use the `win-x86` path on a 32-bit device.

#### Repair Desktop Client

`repair-desktop` replaces only the desktop client payload from the current bundle. It leaves the agent service alone. It needs elevation, and it reads the server URI, tenant, and device ID that the original install saved on the device.

```bash
sudo /tmp/ControlR.Agent.Installer repair-desktop
```

### What The Installer Does

The installer is a bootstrap. It asks your server for the current bundle metadata, checks that the bundle's brand key matches its own, downloads the bundle, and checks its SHA-256 hash before it writes anything.

**Linux.** Extracts the bundle to `/usr/local/bin/Bitbound/ControlR/<instance-id>`. The instance ID defaults to `default`, so a plain install lands in `/usr/local/bin/Bitbound/ControlR/default`. Writes a system unit at `/etc/systemd/system/controlr.agent.service` and a user unit at `/etc/systemd/user/controlr.desktop.service`, then enables and starts the agent, enables the desktop unit globally, and starts the desktop client for users already logged in. The desktop client runs as the console user, not as root. Pass `-i` and both unit names gain the instance ID, for example `controlr.agent-myserver.service`.

**macOS.** Extracts the app bundle to `/Applications/ControlR.app` and the agent to `/Library/Application Support/Bitbound/ControlR/<instance-id>`. Writes three launchd jobs: a LaunchDaemon for the agent at `/Library/LaunchDaemons/app.controlr.agent.plist`, a LaunchAgent for the desktop client at `/Library/LaunchAgents/app.controlr.desktop.plist`, and a LaunchDaemon the updater uses to run installer commands at `/Library/LaunchDaemons/app.controlr.agent.installer.plist`. The desktop client is an agent, not a daemon, because it has to run inside the user's GUI session. An instance ID is inserted as one more dot-separated component in each of these names, and in the bundle name too. With `-i myserver` you get `/Applications/ControlR.myserver.app` and `/Library/LaunchDaemons/app.controlr.agent.myserver.plist`.

**Windows.** Installs to `C:\Program Files\Bitbound\ControlR\<instance-id>` for `win-x64`, or `C:\Program Files (x86)\Bitbound\ControlR\<instance-id>` for `win-x86` on a 64-bit host, creates the agent as an auto-start Windows service with `sc.exe`, and starts it.

The publisher directory in those paths is the vendor segment, `Bitbound` in the standard build. An install that predates the publisher directory moves itself into place during its next automatic update, and its settings file is staged into the new location. [Upgrading](/docs/admin/upgrading) covers that move.

### Device Registration

The installer creates the device on the server only when you pass **both** `--installer-key-id` and `--installer-key-secret`. Passing the secret alone installs the software and registers nothing. The key ID selects the key, and the secret proves you hold it.

Without a key, registration happens later on its own only when `AllowAgentsToSelfBootstrap` is `true` and the server has exactly one tenant. The agent asks for that at connection time. A multi-tenant server rejects it, so use installer keys there.

### Installer Arguments Reference

The option names are the same on every platform, and they are lowercase kebab-case.

| Argument | Required | Description |
|----------|----------|-------------|
| `--server-uri` (`-s`) | Yes | Absolute URL of the ControlR server, including the scheme |
| `--tenant-id` (`-t`) | Yes | GUID of the tenant that owns the device |
| `--installer-key-id` (`-ki`) | No | GUID of the installer key. Registration needs this and `-ks` |
| `--installer-key-secret` (`-ks`) | No | Secret of that installer key |
| `--instance-id` (`-i`) | No | Separates multiple agent installs on one machine. Affects paths, unit names, and log folders |
| `--device-id` (`-d`) | No | GUID of an existing device to reuse. Otherwise the installer reuses the saved ID or generates one |
| `--device-tags` (`-g`) | No | Comma-separated tag GUIDs |
| `--customer` (`-c`) | No | GUID of the customer to assign the device to |
| `--previous-brand-name` | No | Brand name of an agent install this one replaces. Set only during a cross-brand migration. The old install is removed once this brand is installed and running, and the server authorizes the migration |
| `--previous-instance-id` | No | Instance ID of the agent install being replaced, set only during a migration. Omit when that install used the default instance ID |
| `--previous-publisher` | No | Publisher of the agent install being replaced, the vendor directory its paths sit under. Omit when that install predates the vendor directory. Set only during a migration |

`uninstall` and `repair-desktop` accept only `--instance-id`.

Malformed values in `--device-tags` are dropped without a warning. A tag name typed where a GUID belongs is ignored, and the device installs untagged.

## Configuration

ControlR is configured through environment variables prefixed with `ControlR_`. See [Configuration](/docs/configuration) for the full list.

Defaults that matter at install time:

- `ControlR_AppOptions__EnablePublicRegistration`: keep registration open after the first account. Default `false`.
- `ControlR_AppOptions__DisableFirstUserSelfRegistration`: close the one-time first-account signup. Default `false`.
- `ControlR_DeveloperOptions__AllowAgentsToSelfBootstrap`: lets agents register without a key on a single-tenant server. Development and load testing only. Default `false`.
- `ControlR_AppOptions__RequireUserEmailConfirmation`: application default `false`, shipped Compose value `true`.
- `ControlR_AppOptions__MaxFileTransferSize`: cap in bytes for the remote file manager. Shipped value `104857600`. Use a negative number for unlimited, never `0`. The configuration page explains why zero is a trap.

## Next Steps

- **[Agent OS Support](/docs/agent-os-support)**: What each operating system supports, and which architectures are built
- **[Configuration](/docs/configuration)**: Available settings
- **[Reverse Proxy](/docs/admin/reverse-proxy)**: Set up HTTPS with a reverse proxy
- **[Upgrading](/docs/admin/upgrading)**: How to upgrade when new versions are released
