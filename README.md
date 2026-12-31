# Runtime server files

The APK does not package `libmedia_utils.so`, `libsysutil` or any static
`assets/` files. Everything is downloaded at runtime from this self-host server
and verified (size + SHA-256):

- `lib.json` / `libmedia_utils.so` → `NativeLib.java`
- `daemon.json` / `libsysutil` → `Initialize.java`
- `dexshield.json` / `dexshield.zip` → bootstrap `Main.java`
- `update.json` / `app-release.apk` → `UpdateManager.java`

## Self-host server

Run on the mobile itself:

```bash
cd /storage/emulated/0/lowtrickffmax
sh selfhost/start.sh
```

- Public URLs (same device): `http://127.0.0.1:8080/<file>`
- Admin upload page (same device): `http://127.0.0.1:8080/admin`
  - user: `admin`
  - password: `LT-dxeJipQgPxH6sHxf` (see `selfhost/config.json`)
- LAN access: `http://<device-ip>:8080/<file>`

Stop: `sh selfhost/stop.sh`  
Status: `sh selfhost/status.sh`

The server rewrites `url` fields in `lib.json`, `dexshield.json`,
`daemon.json` and `apkUrl` in `update.json` to match the Host header used by
the client, so both `127.0.0.1` and LAN access work.

## Publishing new content

- Runtime lib: replace `server/libmedia_utils.so` and update `server/lib.json`
  (`sha256` + `size`). Version stays `10` / `1.0.10`.
- DEX payload: replace `server/dexshield.zip` and update
  `server/dexshield.json` (`sha256`, `size`, `token`). App version stays
  `3.2` / versionCode `12`.
- APK update: replace `server/app-release.apk` with the signed APK and update
  `server/update.json` (`versionCode`, `versionName`, `apkUrl`, `sha256`).
  Same-version updates show the dialog when `sha256` differs from the
  installed APK.
- `daemon.json` + `libsysutil` work the same way (version `2` / `1.0.2`).

`selfhost/config.json` supports optional TLS (`tls_cert` / `tls_key`) for
public HTTPS deployments; local `127.0.0.1` HTTP works with the app manifest's
`usesCleartextTraffic="true"`.

## Login / Key auth

- APK login URL native `Guard.cpp` me hai: `http://127.0.0.1:8080/api/auth`.
- Keys admin panel ke **Key Generator** tab se generate hoti hain aur
  `selfhost/data/keys.db` me save hoti hain.
- `POST /api/auth` body: `{"key":"LT-....","hwid":"..."}`; response:
  `{"status":true,"code":"OK"}` / `INVALID` / `BANNED` / `DEVICE_LIMIT`.
