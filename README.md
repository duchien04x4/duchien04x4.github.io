# Cooroo: Run & Mix

Three-lane colour-mixing runner for Google Play. `web/` holds the game, `android/` the WebView shell.

## Web

```
cd web
npm ci
npm run dev            # play in a browser, with a simulated Android bridge
npm run check          # types, lint, unit and property tests
npm run e2e            # Playwright, mobile viewport
npm run sim -- solver 1000 1,2,3 gentle
node sim/liveops.ts   # numbers behind the live-operations plan: ad frequency, level anomaly test
npm run sync:android   # build and copy into android/app/src/main/assets/www
npm run site           # privacy.html, terms.html and app-ads.txt for the website, see Release
npm run sync:check     # the same for the self-test app, into android/app/src/check/assets/www
```

## Android

Open `android/` in Android Studio Rabbit 3 (2026.2.3). Node is not needed: the web build is already in assets.

```
cd android
./gradlew :app:testDebugUnitTest :app:assembleDebug :app:bundleRelease --stacktrace
```

`versions`: `android/gradle/libs.versions.toml`; reasons and sources: `android/TOOLCHAIN.md`.

## Play record

Settings, Play record shows how many tries each level took until the first win. It lives in the save file and is never
sent. A tester can copy one line, `COOROO <version> <48 characters>`; the KPI sheet reads two characters per level.

## Rules that must hold

- `web/src/core` is deterministic. Any change there makes every Math Certificate STALE until the bots run again.
- There is no banner API in the bridge, by design.

## Ads

- `android/app/src/main/res/values/ads.xml` holds Google's public test IDs. Never ship them and never click live ads: put the real IDs there only for the release build.
- `AdRules` decides what each age band may be shown, `AdFlow` when an ad may load or open. `GoogleAds` is the only class that calls the ads SDK.
- No ad is requested before the age band is known and, from 13 up, before the consent platform allows it.

## Self-test on a real phone

`./gradlew :app:assembleCheck` builds "Cooroo Check": the release code (R8 on) plus a page that measures frame rate, script
time, cold start and app memory, and opens Google's test ads and the EEA consent form. It installs next to the game as
`com.himidu.cooroo.check`, is signed with the debug key and must never be uploaded to a store.

## Release

1. Put the real AdMob IDs into `android/app/src/main/res/values/ads.xml`.
2. Create the upload key once and keep two backups of the file and its passwords:
   `keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 4096 -validity 10000`
3. Write `android/keystore.properties` (never committed) with four lines: `storeFile` (path from `android/`),
   `storePassword`, `keyAlias`, `keyPassword`.
4. Raise `versionCode` in `android/app/build.gradle.kts` for every upload.
5. `cd android && ./gradlew :app:bundleRelease`, then upload `app/build/outputs/bundle/release/app-release.aab`.

With the key in place the build stops if Google's test ad IDs are still there. Without the key it makes an unsigned bundle.

The website: fill in `site/operator.json`, run `npm run site` in `web/`, and host `site/public/` at the root of the domain
named in the store listing. `npm run site -- draft` shows the pages with the missing details marked.
