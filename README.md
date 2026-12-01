# tuning-mod-gyro

Winlator Tuning **Gyroscope Controls** module.

## Dual purpose

1. **Development / sync** — Kotlin implementation of tilt and gyro aim for a selected Input Controls profile.
2. **On-demand install** — users install `gyro-module.zip` from GitHub Releases via **Tuning Modules**.

## Installable package (`gyro-module.zip`)

```
module.json
runtime.jar          # classes.dex
```

No native libraries. The profile card strings, the in-game Recalibrate row, and the player-1 stick mix stay in the product APK. The module attaches when it is installed. Its settings are stored per profile outside the `.icp` file, so profile import and export do not carry them.

Package version stays **0.1.0** unless the product explicitly bumps it.

## Product wiring

- Catalog id: `gyro`
- Install path: `files/tuning-modules/gyro/`
- APK keeps SPI (`gyro-api`) and `GyroBridge` only
