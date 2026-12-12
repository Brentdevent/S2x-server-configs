# S2x Dedicated Server Configs

| Server | Launcher | Config | Default UDP port | Max players |
| --- | --- | --- | ---: | ---: |
| Multiplayer | [`!start_mp_server.bat`](!start_mp_server.bat) | [`s2x/server_mp.cfg`](s2x/server_mp.cfg) | 27016 | 18 |
| Zombies | [`!start_zm_server.bat`](!start_zm_server.bat) | [`s2x/server_zm.cfg`](s2x/server_zm.cfg) | 27017 | 4 |
| Headquarters | [`!start_hq_server.bat`](!start_hq_server.bat) | [`s2x/server_hq.cfg`](s2x/server_hq.cfg) | 27018 | 47 |

## Setup

1. Place `s2x.exe` in your Call of Duty: WWII installation folder.
2. Copy the `s2x` folder and the launcher for your server next to `s2x.exe`.
3. Open the matching config and set `sv_hostname` to your server's name.
4. For internet play, allow `s2x.exe` through your firewall and forward the server's UDP port. If the server also hosts mod or map downloads, forward the same port over TCP.
5. Run the launcher.

## Configuration

- **Multiplayer and Zombies** use `sv_maprotation` to choose maps and gametypes. Both configs include examples.
- **Headquarters** stays online when empty and doesn't use a map rotation. To change or disable scheduled Flak Gun events, edit `server_hq.cfg` and restart HQ.
- **Mods** are optional. To load `mods/my_mod`, use `set "SERVER_MOD=my_mod"` in the launcher.
- For **multiple servers**, set a different `SERVER_PORT` and `SERVER_CONFIG` in each launcher. If you run Multiplayer and Zombies together, give them separate log paths (`g_consoleLog` and `g_log`).
