# Admins.net Windows 0.4.2

This preview installs the protected machine-wide device service and rebuilt privileged updater on a **fresh Windows 11 x64 installation**. Keep Windows trusted root certificates current. The installer needs administrator access.

Run `Admins.net-0.4.2-x64-setup.exe`, then open company enrollment from the finish page or Machine setup and enter a code from your company Devices page. A distribution key places the device in the approval pool. The service maintains its WebSocket connection and sends five-second keepalives. Signed device-service updates run separately from that connection.

For an elevated unattended fresh installation, use `Admins.net-0.4.2-x64-setup.exe /S`, then complete enrollment through Machine setup or the existing CLI.

**Existing installations:** this installer refuses a different installed release and retains the existing identity. Replacement of older installed privileged updaters is not enabled in this preview. Keep the current installation and identity intact; resetting enrollment or deleting protected files is not an upgrade method. Device-service updates and privileged-bootstrap replacement are separate operations.

The payload and bound uninstaller are publisher-signed with the existing Admins.net release key. The NSIS container does not have Windows Authenticode signing. `SHA256SUMS` identifies the exact installer. WinGet submission is separate and is not claimed here.

Release: 0.4.2, signed sequence 6. Publisher pin: `2d8801d27e8bad633066abd2b0249edcb887de31b0c6de0d6170d4dc96886598`.
