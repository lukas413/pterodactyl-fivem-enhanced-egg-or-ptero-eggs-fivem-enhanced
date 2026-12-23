# FiveM Enhanced Pterodactyl Egg (v2.1)

Custom Pterodactyl egg (`egg-fivem-enhanced-v2.1-gamebuild-fix.json`) for FiveM Enhanced FXServer with an `fd 4` workaround (`4</dev/null`) and default game build (removes forced Legacy game build).

> **Status:** Untested on a running FXServer. Verify startup and config parsing on a staging node before production use.

## Files

- `egg-fivem-enhanced-v2.1-gamebuild-fix.json` — Pterodactyl v2 egg export (`ghcr.io/ptero-eggs/yolks:debian`).

## Key Variables & Allocations

- `FIVEM_LICENSE` — Server license key from `portal.cfx.re`
- `STEAM_WEBAPIKEY` — Steam Web API key or `none`
- `MAX_PLAYERS` — Player limit (`1`–`48`, default `48`)
- `SERVER_HOSTNAME` — Server browser hostname
- `DOWNLOAD_URL` — Linux x64 archive URL (`cfx-server_linux_x64.tar.xz`)
- `TXADMIN_ENABLE` — `1` for txAdmin, `0` to load `server.cfg` directly
- `TXHOST_TXA_PORT` — Separate TCP allocation for txAdmin (default `40120`)
- `TXHOST_GAME_NAME` — `fivem` or `redm`
- `TXHOST_DATA_PATH` — Persistent txAdmin data path (default `/home/container/txData`)

## Notes for Wings / Panel Testing

- Confirm `config.files` template placeholders (`{{server.build.env.*}}`) and startup variables (`{{FIVEM_LICENSE}}`, `{{STEAM_WEBAPIKEY}}`, `{{MAX_PLAYERS}}`) resolve as expected in your panel version.
- `GAME_TYPE` is defined in the egg variables, while the install script currently sets a local `GAME_TYPE` variable rather than writing back to the panel environment.
```[cite: 2, 4]
