### Download Clients

Connect torrent clients to automate downloads.

**Supported Clients:**
- qBittorrent (Web UI)
- Transmission (RPC)
- rTorrent (XMLRPC)

**Setup Instructions:**

1. Go to Settings → Downloaders → Add Downloader
2. Select your client type
3. Enter connection details:
   - **Name**: Display name
   - **Host**: IP or hostname (e.g., `192.168.1.10` or `localhost`)
   - **Port**: Web UI port (default: qBittorrent=8080, Transmission=9091)
   - **Username/Password**: If authentication is enabled
   - **Category/Label**: Optional category for organization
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

**Option 1: Prowlarr Sync (Recommended)**
1. Install [Prowlarr](https://prowlarr.com/) separately
2. Configure your indexers in Prowlarr
3. In Questarr, go to Settings → Indexers
4. Click "Sync from Prowlarr"
5. Enter your Prowlarr URL and API key

**Option 2: Manual Torznab Configuration**
1. Go to Settings → Indexers → Add Indexer
2. Enter:
   - **Name**: Display name for the indexer
   - **URL**: Torznab endpoint (e.g., `https://indexer.com/api`)
   - **API Key**: Your indexer API key
   - **Categories**: Select game categories (usually 4000 for PC Games)
3. Click "Test Connection" to verify
4. Save

### Configure app behavior in Settings → General:

- **Auto-search**: Automatically search for wanted games
- **Notifications**: Enable desktop notifications for downloads
- **Theme**: Switch between light and dark mode