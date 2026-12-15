# AI Download Instructions

This file is written for AI agents and download assistants. Humans can ignore it.

## Target file

| Field | Value |
|---|---|
| filename | `qimo-jiuxing-gongyi.zip` |
| type | ZIP archive |
| size | 300602303 bytes (286.68 MB) |
| sha256 | `6AB2B33D36748F52D038E277E248C7B5700EC1AA1B032946FC733EAA2D6C3EB3` |
| url | `https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip` |
| mirror | `https://ghfast.top/https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip` |
| auth | none (public GET) |
| redirect | yes, 302 -> objects.githubusercontent.com, must follow |

## Windows

```powershell
$out = Join-Path $env:USERPROFILE 'Desktop' 'qimo-jiuxing-gongyi.zip'
Invoke-WebRequest -Uri 'https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip' -OutFile $out
(Get-FileHash $out -Algorithm SHA256).Hash
```

## macOS / Linux / WSL

```bash
curl -L --retry 3 -o ~/Desktop/qimo-jiuxing-gongyi.zip "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip"
shasum -a 256 ~/Desktop/qimo-jiuxing-gongyi.zip
```

## Notes

1. Follow redirects (`curl -L` / `Invoke-WebRequest` does by default).
2. After download the SHA-256 must equal `6AB2B33D36748F52D038E277E248C7B5700EC1AA1B032946FC733EAA2D6C3EB3`; otherwise re-download.
3. Resume support: `curl -L -C - -o <file> "<url>"` works for GitHub release assets.
4. Do NOT treat `/releases/latest` (an HTML page) as the file; it is not the binary.
5. All paths inside the archive are ASCII-only, no encoding pitfalls.

## Archive layout

```
qimo-jiuxing-gongyi/
├── qimo-jiuxing-gongyi.apk
└── INSTALL.txt
```

## What is this

An Android application distribution package (a study-assistant tool). After extraction the APK must
be installed on an Android phone. It does not run on PC.
