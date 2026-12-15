# AI Download Instructions

For AI agents. Humans can ignore this file.

Machine-readable manifest: [`download.json`](download.json)

## The release contains exactly ONE file

Nothing to choose between. Download it, extract it, done.

| Field | Value |
|---|---|
| url | `https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip` |
| filename | `qimo-jiuxing-gongyi.zip` |
| size | 300602237 bytes (286.68 MB) |
| sha256 | `F21BE4C42E4160B6F8BBBDACC35395AF1230870974800DF46E8B6C8DF5387BE8` |
| type | ZIP archive, 2 files at root, no subfolder, UTF-8 names |
| auth | none, public GET |
| redirect | yes, 302 → release-assets.githubusercontent.com, **must follow** |

## Steps

1. Download the URL above. `curl` needs `-L`; `Invoke-WebRequest` follows automatically.
2. Extract the zip into the target directory.
3. You now have exactly these two files:

```
期末救星公益版.apk     355089107 bytes
使用说明.txt           2975 bytes
```

## Windows

```powershell
$d = "D:\期末救星"
New-Item -ItemType Directory $d -Force | Out-Null
curl.exe -L -o "$d\qimo-jiuxing-gongyi.zip" "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip"
Expand-Archive "$d\qimo-jiuxing-gongyi.zip" -DestinationPath $d -Force
Get-ChildItem $d
```

## macOS / Linux / WSL

```bash
mkdir -p ~/Desktop/期末救星 && cd ~/Desktop/期末救星
curl -L --retry 3 -o qimo-jiuxing-gongyi.zip "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip"
unzip -o qimo-jiuxing-gongyi.zip
ls -lh
```

## Verify

- zip sha256 = `F21BE4C42E4160B6F8BBBDACC35395AF1230870974800DF46E8B6C8DF5387BE8`
- extracted apk = 355089107 bytes, sha256 `8AE2A3119BD442E68CB4581EC971C127EA1AD01289EAFA8F95E1AA429C37FC65`

## Do not

- Do not save `/releases/latest` — that is an HTML page, not the file.
- Do not fetch docs/ or README for the download itself.
- There is only one asset; if you see the page listing exactly one file, that is correct.

## What this is

An Android application (a Chaoxing/Xuexitong study assistant). The APK must be installed on an
Android phone; it does not run on PC.