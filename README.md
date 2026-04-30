# TrueNAS Wake-on-LAN Catalog

Custom TrueNAS App Catalog for Wake-on-LAN management tools.

## Apps Included

### WOL Manager
A web-based Wake-on-LAN manager for TrueNAS Scale.

**Features:**
- Web UI for managing WOL-enabled devices
- Quick wake by MAC address
- Save frequently-used devices
- One-click wake for saved devices
- Persistent storage for device list

**Installation:**
1. Add this catalog to TrueNAS
2. Install "WOL Manager" from the catalog
3. Access at `http://your-truenas-ip:3000`

## Adding This Catalog to TrueNAS

1. Go to **Apps** → **Discover Apps** → **Manage Catalogs**
2. Click **"Add Catalog"**
3. Enter:
   - **Catalog Name:** `wol-catalog`
   - **Repository:** `https://github.com/thorn11166/truenas-wol-catalog`
   - **Branch:** `main`
4. Click **Save**
5. The WOL Manager app will appear in your catalog!

## Requirements

- TrueNAS Scale 24.04 or later
- Target devices must have Wake-on-LAN enabled in BIOS and OS
- Devices must be on the same network as TrueNAS

## Usage

1. **Add a Device:**
   - Enter device name and MAC address
   - Optionally add IP address
   - Click "Add Device"

2. **Wake a Device:**
   - Click "Wake" button next to saved device
   - Or use "Quick Wake" for one-off wakes

3. **Manage Devices:**
   - View all saved devices
   - Delete devices you no longer need
   - Data persists across reboots

## Troubleshooting

**"Failed to send WOL packet"**
- Ensure target device has WOL enabled in BIOS
- Check that target has WOL enabled in OS (Windows: Device Manager → Network adapter → Power Management)
- Verify MAC address is correct
- Make sure target is on the same network/subnet

**Container won't start**
- Check TrueNAS app logs: `Apps` → `Installed Apps` → `wol-manager` → `View Logs`
- Verify port 3000 is not in use by another app

## License

MIT License
