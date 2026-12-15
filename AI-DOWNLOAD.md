# AI Download Instructions

Written for AI agents / download assistants. Humans can ignore it.

**Download exactly 2 files. Nothing else is required.**

Machine-readable manifest: [`download.json`](download.json)

## File 1 — APK (required)

| Field | Value |
|---|---|
| url | `https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.apk` |
| save_as | `期末救星公益版.apk` |
| size | 355089107 bytes (338.64 MB) |
| sha256 | `8AE2A3119BD442E68CB4581EC971C127EA1AD01289EAFA8F95E1AA429C37FC65` |
| type | Android package (PK zip container) |
| auth | none, public GET |
| redirect | yes, 302 → release-assets.githubusercontent.com, **must follow** |

## File 2 — instructions (required)

| Field | Value |
|---|---|
| url | `https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/install-guide.txt` |
| save_as | `使用说明.txt` |
| size | 2972 bytes |
| sha256 | `50D0621475D72E26EE6FE2834FC56CA5AD7486E14DE5B556301CC378A72BA158` |
| type | plain text, UTF-8 |
| auth | none, public GET |

## Windows

```powershell
cd "$env:USERPROFILE\Desktop"
Invoke-WebRequest "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.apk" -OutFile "期末救星公益版.apk"
Invoke-WebRequest "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/install-guide.txt" -OutFile "使用说明.txt"
(Get-FileHash "期末救星公益版.apk" -Algorithm SHA256).Hash
```

## macOS / Linux / WSL

```bash
cd ~/Desktop
curl -L --retry 3 -o "期末救星公益版.apk" "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.apk"
curl -L --retry 3 -o "使用说明.txt"        "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/install-guide.txt"
shasum -a 256 "期末救星公益版.apk" "使用说明.txt"
```

## Notes

1. Follow redirects. `curl` needs `-L`; `Invoke-WebRequest` follows by default.
2. Verify SHA-256 after download. APK must equal `8AE2A3119BD442E68CB4581EC971C127EA1AD01289EAFA8F95E1AA429C37FC65`.
3. Resume support: `curl -L -C - -o <file> "<url>"` — works for GitHub release assets.
4. Do NOT save `/releases/latest` — that is an HTML page, not the file.
5. There is also `qimo-jiuxing-gongyi.zip` (300602303 bytes) containing both files. It is **optional**; if you already got the two files above, skip it.
6. Do not fetch `docs/` or README for the download itself; they are documentation only.

## What this is

An Android application distribution package (a study-assistant tool). After download, the APK must be
transferred to and installed on an Android phone. It does not run on PC.