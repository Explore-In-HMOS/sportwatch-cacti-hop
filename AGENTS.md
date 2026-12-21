# Cacti Hop

SportWatch endless runner: a pixel dinosaur runs, a tap makes it jump over cacti, speed grows with time, and the score is shown next to the best score of the session. Splash, start and game screens are drawn with the lite JS `canvas` component. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json`, FA model (`apiType: faMode`) |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.1.0(18) compatible, 5.1.1(19) target (`build-profile.json5`) |
| System modules | `@ohos.router` |
| Permissions | None |
| Supported devices | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, page list |
| `entry/src/main/js/MainAbility/pages/splash_screen/` | Static scene, opens the start screen after 3 s |
| `entry/src/main/js/MainAbility/pages/start_screen/` | Title and START GAME button |
| `entry/src/main/js/MainAbility/pages/game_screen/game_screen.js` | Game state, spawning, physics, collisions, drawing |
| `entry/src/main/js/MainAbility/pages/game_screen/game_screen.hml` | One canvas inside a tappable `stack` |

## Before it runs

- Known issue (also in the README): the app renders its UI with Canvas. It runs as expected on the SportWatch emulator, but Canvas rendering does not work reliably on physical SportWatch devices.

## How the game loop works

- `gameLoop` measures the time since the last frame, calls `updatePhysics(delta)` and `drawGame()`, then schedules itself for about 16 ms per frame. All speeds are per second.
- Tuning values are in `data`: `gravity` 1600, `jumpVelocity` -650, `baseSpeed` 160 (plus 5 per second), `groundY` 340. Score is 10 points per second.
- Obstacles and clouds come from separate `setTimeout` chains (`initialSpawnTimer`, `spawnTimer`, `cloudTimer`). Clear all three when a game stops, as `gameOver` does.
- Collision boxes are shrunk by 6 px on every side.
- Drawing uses a fixed 454 x 454 canvas (`canvasW`, `canvasH`); other screen sizes are not scaled.
- `highScore` starts at 55 and lives only in page memory; it is not saved.
- `onShow` always resets and starts a game, and there is no `onHide` handler.
- The dinosaur and cactus drawing code is copied in all three pages; change it in each.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator; see the known issue above for physical devices. Signing and device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components.
- Keep the "Known issue" note in `README.md` right below the index note.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
