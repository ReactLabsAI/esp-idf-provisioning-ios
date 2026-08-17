# esp-idf-provisioning-ios (ReactLabsAI fork)

An **unmodified fork** of [`espressif/esp-idf-provisioning-ios`](https://github.com/espressif/esp-idf-provisioning-ios), Espressif's Swift ESPProvision library for provisioning WiFi credentials to ESP32 / ESP32-S2 / ESP8266 devices over BLE and SoftAP.

- Forked 2026-05-11, last touched 2026-05-13. Every commit is Espressif's; `master` is **byte-identical to upstream `master`** (0 ahead, 0 behind), so the fork carries no upliance changes.
- Why it was forked is **`unverified`** — with no divergence there is nothing in the code to explain it. The likely intent was a pin, a vendoring experiment, or a planned patch that never landed.
- **Unmaintained. Not a source of truth.** Do not add features here and do not treat it as the upliance provisioning library.
- **Nothing depends on it.** `ios-mobile-app` resolves ESPProvision 3.0.3 straight from `espressif/esp-idf-provisioning-ios` via Swift Package Manager, not from this fork (`Package.resolved`). `android-mobile-app` uses the separate Android library `com.github.espressif:esp-idf-provisioning-android`.
- No deploy, no CI, no live domain, no GCP or Vercel footprint — it appears in neither connection map.
- It is **public**, unlike the rest of the org's repos, because a fork of a public repo cannot be made private. It holds no upliance code, so there is nothing to leak, but do not commit anything proprietary here.
- Apache 2.0, copyright Espressif. Any change would need upstreaming, not forking further.
- If you need to patch ESPProvision behaviour, raise it against upstream or vendor the change in `ios-mobile-app` — see that repo's `CLAUDE.md`.
