# Contributing to Autodoc

## Setup

Needs the Swift 6.0+ toolchain and macOS 14+.

```sh
./build.sh
```

Autodoc is a SwiftPM package that produces a real `.app` bundle — there is no
`.xcodeproj`. `make-dmg.sh`, `notarize.sh` and `release.sh` handle packaging.

For runtime you also need Ollama with `gemma4:e4b` pulled.

## Ground rules

These are the properties the app is sold on. Breaking one is a bug, not a trade-off.

- **Swift 6 strict concurrency, zero warnings.** The project compiles clean today; keep
  it that way.
- **Capture never blocks on the model.** `CaptureEngine` and the inference path stay
  decoupled through the `AsyncStream` pipeline.
- **Nothing leaves the Mac.** The only permitted network destination is the user's own
  Ollama server on localhost. Any new outbound host is a breaking change to the app's
  core claim.
- **Redaction happens before storage.** `Redactor` strips secrets from commands and
  screen text *before* anything is stored, summarised or sent to the model — not after.
- **Raw screen text is never written to disk in the clear.** CryptoKit AES-GCM, key in
  the Keychain.
- **Summaries stay idempotent.** They are keyed by session id and replace their block;
  re-running must never duplicate.

## Tests

```sh
swift test
```

If you touch `Redactor`, add a case to its tests. That class is the difference between a
useful log and a credential leak.

## Making a change

1. Branch from `main`, one concern per pull request.
2. Update [CHANGELOG.md](CHANGELOG.md) under the unreleased heading.
3. If you change what is captured, stored or sent, update [PRIVACY.md](PRIVACY.md) in the
   same pull request.
