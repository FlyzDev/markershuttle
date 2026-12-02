# Installing MarkerShuttle

## Requirements

- Adobe Premiere Pro **25.6 or newer** (Creative Cloud)
- Creative Cloud Desktop, installed and signed in
- Windows or macOS

## Install

MarkerShuttle ships as a UXP plugin package (`MarkerShuttle-v1.0.0.ccx`).

**Option A: aescripts + aeplugins Manager (recommended if you bought on aescripts)**
Open the aescripts + aeplugins Manager app, find MarkerShuttle in your purchases and click **Install**.

**Option B: Double-click the `.ccx`**
1. Quit Premiere Pro.
2. Double-click `MarkerShuttle-v1.0.0.ccx`. Creative Cloud Desktop opens and asks you to confirm the install.
   Because the package comes from outside the Adobe Marketplace, Creative Cloud shows an extra warning. Confirm to continue.
3. Start Premiere Pro and open **Window > UXP Plugins > MarkerShuttle**.

Adobe UXP Developer Mode is **not** required.

## Verify the download (optional)

- macOS: `shasum -a 256 MarkerShuttle-v1.0.0.ccx`
- Windows (PowerShell): `Get-FileHash .\MarkerShuttle-v1.0.0.ccx -Algorithm SHA256`

Expected SHA-256 for 1.0.0:

```
ba34318092fe8b63e75c6aab58e62289ccb5cad2225a50ee9be689712506f9c9
```

## Update

Install the newer `.ccx` the same way. It replaces the previous version. Your Premiere projects are not modified by updating.

## Uninstall

Creative Cloud Desktop > **Stock & Marketplace > Plugins > Manage plugins** > MarkerShuttle > **Uninstall**.

## Troubleshooting

- **Double-click does nothing:** make sure Creative Cloud Desktop is running and up to date, then try again.
- **Panel not in the Window menu:** restart Premiere Pro after installing; check the plugin is enabled under *Manage plugins*.
- **Still stuck:** [open an issue](https://github.com/FlyzDev/markershuttle/issues/new?template=bug_report.yml) with your OS, Premiere version and the exact error text.
