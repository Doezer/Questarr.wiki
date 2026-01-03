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