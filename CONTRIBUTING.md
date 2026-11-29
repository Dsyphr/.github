# Contributing to Dsyphr

Dsyphr is a small, closed-beta project. The most useful contributions right now
are focused bug reports, accessibility findings, translation quality examples
and security reports. Please open an issue before starting a large change so we
can agree on scope.

## Ground rules

- Be respectful. Read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Never commit secrets, keystores, `google-services.json`, Supabase secret keys,
  tokens or personal data.
- Keep changes small and focused. One concern per pull request.
- Do not include other people's messages, email addresses or screenshots without
  consent.
- Security issues go through [SECURITY.md](SECURITY.md), not public issues.

## Development

### Android app

Requirements: JDK 17, Android SDK with API 37.2, and an arm64 emulator or device
for translation work.

```bash
cd App
./gradlew spotlessCheck :app:lintDebug :app:testDebugUnitTest
./gradlew :app:assembleDebug
```

Use `./gradlew spotlessApply` to fix Kotlin formatting. The style is ktlint via
Spotless; the rules live in `.editorconfig`. Compose previews and screenshots
belong in `docs/design/demo/`.

Translation tests run without model files. Real ONNX parity tests are manual and
download the INT8 bundles; see `.github/workflows/translation-ci.yml`.

### Website

```bash
cd dsyphr.github.io
npm install
npm run lint
```

The site is plain HTML/CSS with no build step. Keep internal links, fragments and
the sitemap valid. CI checks HTML, CSS and internal links.

## Branches and pull requests

- Branch from `main`; use `feat/`, `fix/`, `chore/` or `docs/` prefixes.
- Write conventional commit subjects (`feat(chat): ...`, `fix(auth): ...`).
- `main` is protected: pull request required, CI must pass and conversations must
  be resolved before merge.
- Update `CHANGELOG.md` for user-visible changes.
- UI changes need before/after screenshots and a note on device testing.

## Database changes

Schema changes live in `supabase/migrations/` and are applied by the migration
workflow from `main` only. Migrations must be additive where possible, include
RLS for new tables, and never contain production secrets. Add rate limits for
any user-writable table.
