# Preview Pack Manifest Specification

Preview packs live under `previews/<id>/` next to `NoljaTinyEditor.exe`. Each pack directory contains `manifest.txt`, its detached binary signature `manifest.sig`, its DLL binary, and any declared signed asset files.

## Format & Field Order

`manifest.txt` uses UTF-8 `key=value\n` lines (`\n` LF line endings) in strict field order:

Common header fields:
- `id`: Lowercase pack identifier (`[a-z0-9_-]+`, max **48** chars), matching the folder name under `previews/<id>/`.
- `version`: Version string (e.g. `1.0.0`, max 32 chars).
- `abi`: Preview pack API major version (`1` or `2`).
- `arch`: Target architecture (`x64`).

### `abi=1` Manifest (Single Rule)

Followed in order by:
- `input` is `buffer` to read unsaved text via `NoljaPPHost.get_buffer_info` and `NoljaPPHost.read_buffer`, or `file` to read the saved path in `NoljaPPCreateInfo.path_utf16`.
- `extensions`: Comma-separated dot-prefixed lowercase extensions (max **8** entries per rule, e.g. `.md,.markdown`).
- `header`: Lowercase hex magic-byte prefix or empty (`header=`).
- `dll`: Lowercase DLL filename under `previews/<id>/` ending in `.dll` (e.g. `my_pack.dll`).
- `sha256`: 64-character lowercase hex SHA-256 of the `dll` file.

`abi=1` defaults `rule_id="default"`, `default_view=preview` (when `input=file`) or `text` (when `input=buffer`), and `detector=none`.

### `abi=2` Manifest (Multi-Rule & Assets)

`abi=2` extends `abi=1` so a single DLL can register multiple format rules and signed companion asset files (`previews/<id>/<rel_path>`). After `arch=x64`, `abi=2` requires in order:

- `name`: Display name (printable ASCII, 1..64 chars, e.g. `Image`).
- `dll`: Lowercase DLL filename ending in `.dll`.
- `sha256`: 64-character lowercase hex SHA-256 of the `dll` file.
- `asset_count`: Integer count (`0..8`, `PP_MAX_ASSETS`) of additional signed files under `previews/<id>/`.
- `asset<N>` (`N = 0..asset_count-1`): `<rel_path>|<size>|<sha256>`
  - `<rel_path>`: Forward-slash relative path without leading/trailing `/`, `.`, or `..` (max 120 chars, lowercase `[a-z0-9_.-/]`, e.g. `lang/ko.ini`).
  - `<size>`: Expected file byte size (`1..PP_MAX_ASSET_BYTES`).
  - `<sha256>`: 64-character lowercase hex SHA-256 of that file.
- `rule_count`: Integer count (`1..8`, `PP_MAX_RULES`) of matching rules.
- `rule<N>` (`N = 0..rule_count-1`): `<rule_id>|<input>|<default_view>|<detector>|<extensions_csv>|<header_hex>`
  - `<rule_id>` is the unique rule identifier passed in `NoljaPPCreateInfo.rule_id_u8` (`[a-z0-9_-]+`, 1..32 chars, e.g. `raster_a`, `svg`).
  - `<input>`: `buffer` or `file`.
  - `<default_view>`: Default view mode for new tabs (`text`, `split`, or `preview`).
  - `<detector>`: Content sniffer (`none` or `json_sniff`).
  - `<extensions_csv>`: Comma-separated dot-prefixed extensions (max **8** entries per rule, e.g. `.png,.jpg,.gif`); may be empty only when `<detector>` is not `none`.
  - `<header_hex>`: Lowercase hex magic prefix (or empty).

No undeclared files may exist inside `previews/<id>/`: official pack staging and post-update verification enforce strict allowlist equality against `manifest.txt`, `manifest.sig`, `dll`, and `asset0..asset<asset_count-1>`.

For `abi=2`, export `NoljaPreviewPackGetApi` and return a `const NoljaPPApi *` with `abi_major = NOLJA_PP_ABI_V2`. Its `create` callback receives the matched rule as `info->rule_id_u8` with byte count `info->rule_id_len`. A single DLL can also return a v1 table when the host requests `NOLJA_PP_ABI_V1`. See [the public ABI header](../src/preview_pack_api.h) for the function signatures and size checks.

`NoljaPPHost.open_url` accepts navigation requests on the UI thread. The editor copies each accepted URL and processes the queue after outstanding pack callbacks return. Closing the source preview cancels its queued requests.

## Trust Policy & Signature

1. **Signed Mode (Production Default, `PP_TRUST_SIGNED`)**: Release builds verify `manifest.sig` (detached **RSA PKCS#1 v1.5 + SHA-256** signature over `manifest.txt` using `scripts\sign-pack.ps1` and the embedded `BCRYPT_RSAPUBLIC_BLOB` public key in [src/preview_pack_pubkey.h](../src/preview_pack_pubkey.h)), the `dll` byte size and SHA-256 hash, and every `asset<N>` file size and SHA-256 hash before loading the DLL.
2. **Developer Override (`#ifdef NOLJA_PP_DEV_UNSIGNED`)**: Compiling with `/DNOLJA_PP_DEV_UNSIGNED` permits unsigned local development packs (intended solely for local test builds, never release artifacts).
