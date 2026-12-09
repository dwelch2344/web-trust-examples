# web-trust-examples

Small, self-contained browser demos of web trust primitives. No build step, no dependencies.

Live: https://dwelch2344.github.io/web-trust-examples/

## Examples

| Example | What it shows |
| --- | --- |
| [Passkey signing](examples/passkey/passkey-sign.html) | Sign arbitrary data with a passkey (WebAuthn) and verify the proof anywhere with WebCrypto |

## Run locally

```sh
python3 -m http.server -d examples 8000
# http://localhost:8000/
```

WebAuthn needs https or localhost, so `file://` won't work.

## Add an example

1. Put it in `examples/<name>/`.
2. Link it from `examples/index.html` and the table above.
3. Merge to `main`. Everything under `examples/` deploys to GitHub Pages.
