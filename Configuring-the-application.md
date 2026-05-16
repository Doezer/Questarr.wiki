# Configuration Guide

## Initial Setup

Upon first launch, Questarr will guide you through an initial setup wizard:

1. **Create Admin Account**: Set up your username and password.
2. **Configure IGDB**: You **must** provide your IGDB Client ID and Client Secret. These are required for the application to function (game discovery, metadata, search).

### How to get IGDB Credentials

Questarr uses the IGDB API (via Twitch) for game metadata. You need to register a free application to get credentials:

1. Go to the [Twitch Developer Portal](https://dev.twitch.tv/console)
2. Register a new application (Name it 'Questarr')
3. Set Redirect URI to `http://localhost` (or your domain)
4. Select **'Application Integration'** as the category
5. Copy the **Client ID**
6. Click **'New Secret'** to generate and copy your **Client Secret**

## IGDB Configuration

If not configured during the initial setup :

- **Where:** Settings Page → IGDB API
- **Behavior:** Credentials entered here are stored securely in the database.
- **Precedence:** Settings configured in the UI **override** any environment variables. This allows you to update keys without restarting the container.

---

### Download Clients

Connect clients to automate downloads.

**Supported Clients:**

- qBittorrent
- Transmission
- rTorrent
- NZBGet
- sabnzbd

**Setup Instructions:**

1. Go to Settings → Downloaders → Add Downloader
2. Select your client type
3. Enter connection details:
   - **Name**: Display name
   - **Host**: IP or hostname (e.g., `192.168.1.10` or `localhost`)
   - **Port**: Web UI port (default: qBittorrent=8080, Transmission=9091)
   - **Username/Password**: If authentication is enabled
   - **Category/Label**: Optional category for organization
   - **Eventual other settings depending on the downloader**
4. Click "Test Connection"
5. Save

**qBittorrent Setup:**

- Enable Web UI in Tools → Options → Web UI
- Set username and password
- Note the port (default 8080)

**Transmission Setup:**

- Enable RPC in settings
- Set RPC port (default 9091)
- Enable authentication if desired

### Configuring Indexers

Indexers search for game torrents across configured sites.

#### Option 1: Prowlarr Sync (Recommended)

1. Install [Prowlarr](https://prowlarr.com/) separately
2. Configure your indexers in Prowlarr
3. In Questarr, go to Settings → Indexers
4. Click "Sync from Prowlarr"
5. Enter your Prowlarr URL and API key

#### Option 2: Manual Configuration

1. Go to Settings → Indexers → Add Indexer
2. Enter:
   - **Name**: Display name for the indexer
   - **URL**: endpoint (e.g., `https://indexer.com/api`)
   - **API Key**: Your indexer API key
   - **Categories**: Select game categories (usually 4000 for PC Games)
3. Click "Test Connection" to verify
4. Save

### Configure app behavior in Settings → General

The **General** tab contains the **Auto-Search & Download** settings:

- **Enable Auto-Search**: Periodically search indexers for wanted games.
- **Search Interval (hours)**: How often Questarr runs auto-search (1 to 168 hours).
- **Search Unreleased Games**: Include upcoming/delayed games in auto-search.
- **Auto-Download Single Releases**: Automatically download when exactly one release is found. Disabled by default.
- **Notify on Multiple Releases**: Send a notification when multiple releases are available.
- **Notify on Game Updates**: Send a notification when updates/patches are found.

> Note: All options except **Enable Auto-Search** are shown when auto-search is enabled.

### Configure download filters in Settings → Rules

The **Rules** tab contains **Download Rules** used for auto-search and as defaults in the manual download dialog:

- **Minimum Seeders**: Only show releases with at least this many seeders (`0` disables the minimum).
- **Default Sort Order**: Seeders (high to low), Date (newest first), or Size (largest first).
- **Content Types to Show**: Enable/disable categories:
  - Main Game
  - Updates & Patches
  - DLC & Expansions
  - Extras

### Configure external integrations in Settings → Services

The **Services** tab includes:

- **Steam Integration**:
  - **Steam ID (64-bit)** field to sync your Steam Wishlist.
- **IGDB API**:
  - **Status** indicator (database, environment variable, or not configured).
  - **Client ID** and **Client Secret** fields.
  - Credentials saved here override `IGDB_CLIENT_ID` and `IGDB_CLIENT_SECRET`.
- **xREL.to**:
  - **API base URL** selector (`https://xrel-api.nfos.to` mirror or `https://api.xrel.to`).
  - **Include scene releases** toggle.
  - **Include P2P releases** toggle.
- **Advanced**:
  - **IGDB API Rate Limit (requests/second)**, configurable from `1` to `4` (default is `3`).

### Manage account credentials in Settings → Account

The **Account** tab provides **Change Password** with:

- **Current Password**
- **New Password**
- **Confirm New Password**

### Run maintenance tasks in Settings → System

The **System** tab currently provides:

- **Maintenance → Refresh Metadata**: Refresh all games in your library with the latest IGDB metadata.

### Configure HTTPS in Settings → Security

The **Security** tab contains **SSL/HTTPS Configuration**:

- **Enable SSL** toggle.
- **SSL Port** display (configured via `SSL_PORT`, default `9898`).
- **Certificate Path** and **Private Key Path** fields (with file browser).
- **Force HTTPS** toggle to redirect HTTP traffic to HTTPS.
- **Certificate Status** panel (issuer/subject/validity and self-signed detection).
- Self-signed certificate actions:
  - Generate self-signed certificate.
  - Renew self-signed certificate.
- Upload actions:
  - Upload certificate file (`.crt`, `.pem`, `.cer`).
  - Upload private key file (`.key`, `.pem`).

> Note: SSL/HTTPS changes require a server restart to apply.
