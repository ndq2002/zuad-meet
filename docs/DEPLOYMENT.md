# ZUAD Meet — Self-Hosted Deployment & Activation Guide

## 1. Verify Package Integrity (SHA-256)

Every official release includes `.sha256` sidecars and a combined `SHA256SUMS.txt`.

**Linux / macOS:**
```bash
sha256sum -c Meeting2027-Linux-Docker-AllInOne-x64.zip.sha256
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\Meeting2027-Server-Windows-x64-Setup.exe -Algorithm SHA256
```

---

## 2. Linux Docker All-in-One (Fresh Install)

**Requirements:** Linux `x86_64`, Docker Engine 20.10+, 2 GB RAM, 10 GB free disk. No outbound internet required.

```bash
unzip Meeting2027-Linux-Docker-AllInOne-x64.zip -d zuad-meet
cd zuad-meet
sudo bash install.sh
```

- Opens on `http://<server-ip>:8080` by default (LAN HTTP ready out of the box).
- Includes **1 free trial meeting room** immediately after initialization.
- All database volumes, uploads, and license state persist outside the container image.

---

## 3. Linux Docker Offline Delta Upgrade (32 MB)

For existing Linux Docker All-in-One installations — preserves all PostgreSQL data, templates, door pairings, and licenses:

```bash
tar -xzf Meeting2027-Linux-Docker-DeltaUpgrade-x64.tar.gz
cd meeting2027-delta-*
sudo bash upgrade.sh
```

---

## 4. Windows Server Installer (No Docker Needed)

1. Right-click `Meeting2027-Server-Windows-x64-Setup.exe` and select **Run as Administrator**.
2. Follow the setup wizard — it installs the bundled PostgreSQL instance, Windows service, and tray manager.
3. Open `http://localhost:8080` (or `http://<lan-ip>:8080` from other devices on the LAN).

---

## 5. License Activation & Room Expansion

Your self-hosted console starts with **1 free trial room**. To expand rooms or unlock enterprise add-ons:

1. Open **Settings → License** in your local ZUAD Meet admin console.
2. **Online Activation (Fastest)**: Enter your **8-digit activation code** provided after purchase and click **Activate**.
3. **Air-Gapped Offline Activation**: Copy your **Installation / Hardware Fingerprint** from the License page, send it to [andy@uad360.com](mailto:andy@uad360.com), and import the signed `.lic` certificate file directly in the console.
4. All paired door displays automatically synchronize the updated room entitlements.

---

## 6. Door Display Pairing (6-Digit Code)

1. In the admin console, open **Devices → Door Displays → Pair New Screen** to generate a 6-digit code.
2. Launch the door display app (App Store iPad app, Android APK, Linux `./meeting-door`, or Windows client).
3. Enter your server address (e.g. `https://cloud.uad360.com` or `http://192.168.1.50:8080`) and the **6-digit code**.

---

## Support

- Quote & Perpetual Licensing: [https://meet.uad360.com/quote/](https://meet.uad360.com/quote/)
- Email: [andy@uad360.com](mailto:andy@uad360.com)
- WhatsApp: [https://wa.me/qr/OYJTW3CNII3JF1](https://wa.me/qr/OYJTW3CNII3JF1)
