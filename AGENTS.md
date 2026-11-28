# AGENTS.md

SadieBoard is ESP32 touchscreen firmware that shows a surf forecast (waves, wind, tide) for a saved spot and has a built-in "dodge the sharks" surf game with a global leaderboard. The same C++ also compiles to WebAssembly for a browser emulator. The code was imported from the Surf Board / Surf CYD project and still uses those names (`surfcyd.*`, "Surf CYD server").

Stack: Arduino framework on PlatformIO (`espressif32 @ 6.4.0`, board `esp32dev`, which builds with Arduino core 2.0.11 and GCC 8.4), ArduinoJson 6, GFX Library for Arduino 1.5.8, XPT2046_Touchscreen. Emulator: Emscripten, not pinned (`emulator/setup.sh` installs the latest emsdk; the build was checked with 3.1.74). Web servers: Node + Express 4; the high-score API also uses `pg`, `cors`, `dotenv`.

## Where it runs

- Hardware: ESP32 dev board with a 3.5" ST7796 320x480 IPS SPI display and an XPT2046 resistive touch panel. Pins are `#define`s in `include/Config.h`.
- Web emulator: root `server.js` serves `emulator/` at `/SurfBoard/` (its comment says the main site proxies that path) and at `/`; keep both. `emulator/.gitignore` says `surfcyd.js` and `surfcyd.wasm` are committed for a Railway deploy. No hosting config is in the repo, so which branch deploys is unknown: assume a push to `main` can go live.
- High-score API: the firmware, and the web emulator from the browser, call the base URL in `API_BASE` in `src/Database.cpp`. Nothing confirms that `api/` is the code running there. `api/README.md` describes deploying it as a Railway service from this repository, so assume a push to `main` can redeploy it too.

## Repo map

- `platformio.ini`: one env, `esp32_35_st7796`, with the `huge_app.csv` partition table.
- `src/main.cpp`: `setup()` runs first-boot welcome, name entry, Wi-Fi, NTP, location and wave-height setup. `loop()` fetches the forecast, draws it, then polls touch for 15 minutes (`REFRESH_INTERVAL_MS`). Shared UI state lives here as globals.
- `src/Config.cpp`, `include/Config.h`: default spots, SPIFFS file paths, pins, touch calibration, refresh interval, Open-Meteo URLs.
- `src/Network.cpp`: Wi-Fi connect, Open-Meteo geocoding and marine forecast, NOAA tide predictions (blends up to 3 nearby stations), NWS wind, and the station and grid caches.
- `src/Display.cpp`: display init, `drawButton`/`showStatus`, and the forecast, settings, stored-files viewer, welcome and name-confirm screens.
- `src/TouchUI.cpp`: touch mapping, the on-screen keyboard, the setup screens (Wi-Fi, location search and pick list, default spot, wave height), and the main/settings touch handlers.
- `src/Game.cpp`: surf game, local high score (`/high_score.json`), leaderboard screen.
- `src/Database.cpp`: HTTP client for the high-score API (`GET`/`POST /records`).
- `src/Storage.cpp`: `logInfo`/`logError` and the SPIFFS JSON save/load/delete helpers. Tide direction has save and delete only (`src/main.cpp` recomputes it from the hourly tide check), and the player name has no delete.
- `src/Theme.cpp`: dark and light palettes, plus `applyTheme()`.
- `include/`: one header per module. `Types.h` holds the shared structs.
- `emulator/`: `Makefile`, `setup.sh` (installs emsdk), `index.html` (canvas UI), `canvas_bridge.js`, `main_emulator.cpp` (the `main()` that calls `setup()`/`loop()`), `shims/` (browser stand-ins for the Arduino, GFX, touch, SPIFFS, WiFi and HTTPClient headers), and the committed `surfcyd.js` and `surfcyd.wasm` build output.
- `server.js`, `package.json`, `package-lock.json`: static server for `emulator/`.
- `api/`: Express + Postgres high-score API. `api/test_api.sh` is a curl smoke test.
- `GLOBAL_HIGHSCORE_README.md`, `api/README.md`: older notes on the leaderboard and the API. Parts are out of date (they name `DB_API_URL`, `getPlayerNameInput()` and a `POST /highscore` world-record flow; the firmware uses `API_BASE` and posts every score to `POST /records`), so trust the code and do not run their deploy steps. `Readme.md` is empty.

## Commands

- Build firmware: `pio run` (verified, through Docker: `MSYS_NO_PATHCONV=1 docker run --rm -v pio-cache:/root/.platformio -v "<repo>:/work" -w /work python:3.12-slim bash -c "pip install -q platformio && pio run"`). It reports one existing `-Woverflow` warning at `src/Game.cpp:139`.
- Flash: `pio run -t upload`. Serial monitor: `pio device monitor -b 115200`. Not run: these need the board.
- Build the emulator: `cd emulator && make` (verified in the `emscripten/emsdk:3.1.74` Docker image as `mkdir -p /tmp/out && make OUTPUT=/tmp/out/surfcyd.js`, so the committed files were not overwritten; emcc stops if the output folder does not exist). It needs `emcc` on PATH: `./setup.sh` clones emsdk into `~/emsdk` and installs the latest release, then run `source ~/emsdk/emsdk_env.sh` (not run). It also needs ArduinoJson from `.pio/libdeps/`, so run `pio run` first. Without emcc or ArduinoJson every `make` target stops, `clean` and `serve` included.
- `make`, and `make serve` whenever a source is newer than `surfcyd.js`, overwrite the committed `surfcyd.js` and `surfcyd.wasm`, and `make clean` deletes them. Those two files are what `server.js` serves to the browser. Headers in `include/` are not Makefile prerequisites, so after a header-only change `make` keeps the old build: force the rebuild with `make -B` (add `OUTPUT=/tmp/out/surfcyd.js`, as above, to keep the committed files).
- Serve the emulator: `npm ci && npm start` from the repo root (verified with `node server.js`, the `start` script; `PORT` defaults to 8080). `make serve` in `emulator/` serves on port 8000 with `python3 -m http.server` (not run).
- Run the API: `cd api && npm install --no-package-lock && npm start` (verified with `node server.js` against a local Postgres container that had the `records` table). `api/` has no lockfile, and a plain `npm install` leaves an untracked `api/package-lock.json`: do not commit it. `npm run dev` uses nodemon (not run). A local Postgres without SSL needs `?sslmode=disable` on `DATABASE_URL`, because the code forces SSL.
- API smoke test: `bash api/test_api.sh [base_url]` (verified locally). It inserts TEST1 and TEST2 rows, so never point it at the deployed API.
- There are no unit tests, linters or CI.

## Configuration

- Firmware: no environment variables. Everything is compile-time (`include/Config.h`, `API_BASE` in `src/Database.cpp`) or stored at runtime on SPIFFS.
- Root `server.js`: `PORT`.
- `api/server.js` reads `DATABASE_URL` (required; the server exits without it), `PORT` (default 3000) and `API_KEY` (optional; if set, every route except `/health` needs it in an `X-API-Key` header or an `?apikey=` query). `api/.env.example` lists them. `api/.env` is gitignored and must stay out of git.

## Conventions

- Each module has a header in `include/` and code in `src/`. Code is free functions. Shared globals are declared `extern` in the headers (`Config.h`, `Display.h`, `Theme.h`, `TouchUI.h`); `src/TouchUI.cpp` also declares three `main.cpp` globals `extern` just above `runSettingsScreenModal()`.
- Each persisted setting is a small JSON file on SPIFFS: add the path in `Config.cpp`/`Config.h` and a save/load/delete set in `Storage.cpp`. Settings "Reset All" (the `tideButton` branch of `handleSettingsScreenTouch()` in `src/TouchUI.cpp`) deletes the settings files one by one (not the player name or the local high score) and restarts, so add any new settings file there too.
- Keep existing SPIFFS paths and JSON keys. Saved files survive a normal firmware upload, so a renamed path or key reads as missing on devices in use. `emulator/index.html` (`seedDemoData()`) and `emulator/main_emulator.cpp` seed `/wifi.json`, `/location.json` and `/player_name.json` in browser storage with the same keys.
- Screens fill `Rect`s for hit-testing. Touch handlers return int codes that `loop()` acts on: 1 Wi-Fi/location changed, 2 redraw settings, 3 open settings, 4 back, 5 files viewer, 6 start game, 7 leaderboard.
- Logging mostly goes through `logInfo`/`logError` (serial at 115200).
- The emulator compiles `src/` unchanged. A new Arduino or library API used in firmware needs a matching stub in `emulator/shims/`. A new `.cpp` must be added to `SRCS` in `emulator/Makefile`. The emulator builds with clang and `-std=gnu++17`, while `pio run` uses GCC 8.4, so run both builds after a firmware change.
- API routes are plain `app.get`/`app.post` handlers in `api/server.js` that take `requireApiKey`; only `/health` skips it.

## Gotchas

- The display inverts colors. `applyTheme()` XORs every theme color, and the raw colors in `Game.cpp`/`Display.cpp` are already inverted (see the comments next to them). Never "fix" a color without checking it on the panel or in the emulator.
- Touch is mapped inverted on both axes using `TOUCH_MIN_X/MAX_X/MIN_Y/MAX_Y`. These per-panel calibration values and the pins in `include/Config.h` match this board (display and touch share one SPI bus, see `setupTouch()`): do not change them. `emulator/shims/XPT2046_Touchscreen.h` repeats the four `TOUCH_*` values and assumes a 480x320 canvas, so copy any calibration change there in the same commit.
- First boot is detected when none of the Wi-Fi, location, theme or wave-preference files exist. `SPIFFS.begin(true)` formats the filesystem if mounting fails. Changing `board_build.partitions` can move or resize SPIFFS, and the next boot then formats it, wiping Wi-Fi, location, player name and the local high score.
- Tide requests are skipped until NTP has synced. `setup()` waits up to 20 s for it.
- Heap is tight during HTTPS. `fetchSurfForecast()` in `src/Network.cpp` asks Open-Meteo for one day, frees that payload before the next TLS call, fetches tide before wind on purpose, and uses ArduinoJson filters with the compact NWS `/forecast` endpoint, not `/forecast/hourly`. Keep that order and those limits, and keep the `User-Agent` header on the api.weather.gov calls. The emulator has browser memory and will not show heap failures.
- Every wait or polling loop must call `delay()`. In the emulator `delay()` is `emscripten_sleep()` (ASYNCIFY), which is where the browser gets control back and delivers clicks, so a loop without it freezes the tab.
- The emulator makes real network calls: its HTTPClient shim uses the browser's `fetch()` (`emulator/shims/HTTPClient.h`, `shim_impl.cpp`) and its WiFi shim always reports connected. Running it calls the live forecast APIs and the `API_BASE` high-score API. A game that ends with a shark hit and a score above 0, on a board or in any emulator, posts a real `/records` row (player name "Emulator" by default, from `emulator/main_emulator.cpp`). When testing, leave the game with its Exit button, which returns without posting.
- Devices in use get no remote updates: the firmware has no OTA code and `huge_app.csv` has a single 3 MB app slot, so `api/server.js` must stay compatible with them. Keep `GET /records` a JSON array of `{name, score, created_at}`, highest score first, with `LIMIT 10`: the firmware treats the first row as the world record and parses the reply into a 4 KB `DynamicJsonDocument`, so returning every row (as the "returns all records" comment says) breaks the leaderboard once the table grows. `POST /records` takes `{name, score}` and must answer 200 or 201. Keep `/highscore`, `/leaderboard` and `/health` too (the firmware does not call them, but callers outside the repo may), and keep `cors()` open, because the web emulator calls the API from the browser.
- `src/Database.cpp` sends no `X-API-Key` header, so with `API_KEY` set the API answers 401 to every firmware request (`GET` and `POST /records`). Change the firmware first if the API ever needs a key.
- There are no migrations. The `records` table is created by hand (schema in `api/README.md` and in the startup error in `api/server.js`), and the API exits at startup if it is missing. Its rows are the live leaderboard: never run schema changes or deletes against the deployed database. The `create_table.sql` that `api/README.md` mentions is not in the repo.
- Root `server.js` redirects `/SurfBoard` to `/SurfBoard/`. Express routing is not strict, so `/SurfBoard/` also matches and redirects to itself. `/SurfBoard/index.html` works.
- The committed `surfcyd.wasm` is not a byte-for-byte build of the current source (a local rebuild has a different size). Rebuild and commit it on purpose only if the web emulator should change.
- `AGENTS.md` and `CLAUDE.md` are not under `emulator/`, so the web server does not serve them. Do not add docs inside `emulator/`, because everything there is public.
