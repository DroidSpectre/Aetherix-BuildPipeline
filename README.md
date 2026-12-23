# Aetherix Build Pipeline

**The shared no-Gradle Android builder for the Aetherix family of apps**
(Aetherix-HF, LatchKey, Sojourner, BionicShell, …). One generic script +
a per-project `build.json` config. Nothing project-specific is baked in.

> **Tools are never bundled here.** The JDK, Android SDK, build-tools,
> ECJ, NDK, etc. are large third-party downloads — fetch them per
> [`fetch-tools.sh`](fetch-tools.sh) and point env vars at them.
> Secrets (keystores, passwords) are never committed either.

## Use it in your project

```sh
# 1. Get this pipeline (clone once, reuse everywhere):
git clone https://github.com/DroidSpectre/Aetherix-BuildPipeline /path/to/pipeline

# 2. In your project: copy the example config, edit versions/paths/signing:
cp /path/to/pipeline/build.json.example build.json

# 3. Build:
bash /path/to/pipeline/build-apk.sh --dry-run   # config + toolchain check
bash /path/to/pipeline/build-apk.sh             # full build + publish
bash /path/to/pipeline/build-apk.sh --overwrite # dev rebuild of same version (see rules)
```

Your project repo keeps its own `build.json` (versions, paths, signing
names, hooks). The builder itself lives here, once.

## How it works

```
build.json ──► build-apk.sh
  pre_build hooks ──► aapt2 compile ──► aapt2 link (+R.java, +assets)
  ──► javac (or ECJ) ──► D8 ──► zip dex ──► zipalign ──► apksigner
  ──► post_build hooks ──► publish + SHA256SUMS (+ optional source tarball)
```

Requirements on the host: `python3`, JDK 17, Android SDK platform
(android-35+), build-tools 36.0.0 (`aapt2`, `d8.jar`, `zipalign`,
`apksigner`), `zip`, `tar`. Node only if your hooks use it.

### Universal rules

- **`versionCode` is immutable identity.** Publishing refuses a reused
  code. `--overwrite` exists for *unpublished* dev rebuilds only — once
  a version is published (release dir / GitHub Release), bump instead.
  Never overwrite published bytes under the same version.
- Every publish writes `SHA256SUMS`; projects may add Ed25519 signing
  via a `post_build` hook (LatchKey does).
- Toolchain via env: `JAVA_HOME`, `ANDROID_HOME`, `AAPT2`, `R8JAR`,
  `ANDROID_JAR`, `ZIPALIGN`, `APKSIGNER`, `ECJ_JAR` (optional).
- Vendored jars under `<root>/libs/*.jar` are auto-discovered onto the
  compile/dex classpath.

## `build.json` schema

| Field | Meaning |
|---|---|
| `versionName` / `versionCode` | Stamps; keep in sync with manifest/version.properties (add a `pre_build` check hook if you want the pipeline to refuse mismatches) |
| `app.name` / `app.package` / `app.minSdk` / `app.targetSdk` | APK naming, package, SDK levels |
| `paths.src/res/manifest/assets/out/releaseDir/publishDir` | Layout (`publishDir` = on-device Download mirror; empty = local only) |
| `signing.keystore/alias/storePass/keyPass` | Local keystore (gitignored; supply the file + passwords locally) |
| `publish.sourceArchive` | `true` → whole-tree tarball excluding `build/`, keystores, `tools/` |
| `hooks.pre_build[]` / `hooks.post_build[]` | Shell commands, cwd = project root, run in order; non-zero aborts |

## Worked examples (`examples/`)

Reference shapes contributed by the projects that built this pipeline:

- **LatchKey** (`examples/latchkey.build.json`): discovery + SBOM +
  Ed25519 signing in hooks calling the project's own `scripts/*.mjs`.
  Assets (`-A`) passed only when `paths.assets` exists.
- **Sojourner** (`examples/sojourner.build.json`): plain pipeline, no
  hooks; `libs/` holds archive jars.
- **BionicShell** (`examples/bionicshell.build.json`): ECJ instead of
  javac (`ECJ_JAR` env), native compile + llama fetch as `pre_build`
  hooks, tests as `post_build`. Version source is
  `app/version.properties` — mirror it into `build.json` (or generate
  `build.json` from it in a hook).

Adding your own step: `pre_build` (prep/generated code) or `post_build`
(tests, signing manifests, publishing extras). Keep the generic builder
free of project logic.

## Migrating an existing app

1. Copy `build.json.example`, fill versions/paths/signing.
2. Move project-only prep (generated site, native builds, signing) into hooks.
3. Run `--dry-run`, fix toolchain paths, run full build, compare APK
   badging (`aapt2 dump badging`) with the old artifact, verify checksums.
4. Keep the old script one release as fallback; delete after parity.

## Fetching the tools

Run [`fetch-tools.sh`](fetch-tools.sh) — it *prints* the commands
(nothing auto-executes). Summary: JDK 17 + Android SDK
(`sdkmanager "platforms;android-35" "build-tools;36.0.0"`) + your own
`keytool`-generated keystore. Optional, only for projects whose hooks
need them: ECJ jar, NDK, cross-compilers, llama fetch.

## What does NOT belong here

- Toolchain binaries (JDK/SDK/NDK/ECJ) — fetched, gitignored everywhere
- Keystores, passwords, tokens — local only, never committed
- Project-specific build logic — that lives in each project's hooks
  and `scripts/`, staying in the project repo
