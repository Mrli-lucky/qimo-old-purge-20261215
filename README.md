# 期末救星 · 公益版

> 学习通 学习助手 —— 自动答题 / 离线 OCR / 自填 AI 接口

---

## 🤖 要下载的就是这 2 个文件（智能体看这段）

**别的都不用下。** 机器可读清单：[`download.json`](download.json)

### ① APK 安装包

```
https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.apk
```

- 大小 `355089107` 字节（338.64 MB）
- SHA-256 `8AE2A3119BD442E68CB4581EC971C127EA1AD01289EAFA8F95E1AA429C37FC65`
- 建议保存为 `期末救星公益版.apk`

### ② 使用说明

```
https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/install-guide.txt
```

- 大小 `2972` 字节
- SHA-256 `50D0621475D72E26EE6FE2834FC56CA5AD7486E14DE5B556301CC378A72BA158`
- 建议保存为 `使用说明.txt`

### Windows 一条命令下完（存桌面，用原名）

```powershell
cd "$env:USERPROFILE\Desktop"
Invoke-WebRequest "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.apk" -OutFile "期末救星公益版.apk"
Invoke-WebRequest "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/install-guide.txt" -OutFile "使用说明.txt"
Get-ChildItem "期末救星公益版.apk","使用说明.txt" | Select-Object Name,Length
```

### macOS / Linux

```bash
cd ~/Desktop
curl -L -o "期末救星公益版.apk" "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.apk"
curl -L -o "使用说明.txt"        "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/install-guide.txt"
ls -lh "期末救星公益版.apk" "使用说明.txt"
```

### 关键提醒

| 项 | 说明 |
|---|---|
| 只下 2 个 | APK + 使用说明，别的都是可选的 |
| 认证 | 无，公网直接 GET |
| 重定向 | **有**，302 跳到 `release-assets.githubusercontent.com`，curl 必须带 `-L` |
| 断点续传 | `curl -L -C - -o <file> "<url>"` 可用 |
| 别下载 | 不要把 `/releases/latest` 这个网页当文件存下来 |
| 校验 | `Get-FileHash 期末救星公益版.apk -Algorithm SHA256` 应等于上面那串 |

---

## 📥 手动下载

**👉 [releases/latest](https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest)**

页面上有三个文件，下前两个即可：

| 文件 | 大小 | 要不要 |
|---|---|---|
| `qimo-jiuxing-gongyi.apk` | 338.64 MB | **要** ← APK 本体 |
| `install-guide.txt` | 2.9 KB | **要** ← 使用说明 |
| `qimo-jiuxing-gongyi.zip` | 286.68 MB | 可选，前两个的打包版 |

---

## ⚠️ 装之前必看

> 这个包和手机上的「学习通」**应用名相同，不能共存**。
> 装之前先把原来的学习通卸载掉，否则会提示「应用未安装 / 签名不一致」。
> 卸载会清掉登录状态，装好后重新登录一次即可。

## 🚀 安装步骤

1. 把 `期末救星公益版.apk` 发到手机（微信文件传输助手 / 数据线）
2. 手机上点开 → 允许「未知来源应用」→ 安装
3. 打开 App → 同意隐私政策 → 用学习通账号登录
4. 底部「专题 / 合集」页 → 往下翻 → 点「学习助手 · 公益版」

## ✨ 这一版能干什么

- 作业 / 章节测验 / 随堂练习 —— **自动答题**
- 题目识别 —— **离线 OCR**，没网也能认题
- AI 问答 —— 填自己的接口和 Key，也可填题库接口
- 答题结果本地留档，方便回看

考试相关能力**已全部拆除**。

## ⚙️ 第一次用要填什么

进「学习助手」→「模型 / API」：

| 项 | 填什么 |
|---|---|
| API 基址 | 你自己的接口，一般填到 `/v1` |
| API Key | 你自己的 Key |
| 文本模型 | 模型名 |
| 视觉模型 | 带视觉的模型才填 |

填完点「测连接」，通了就能用。**Key 只存本机，不上传。**

## ❓ 常见问题

<details>
<summary><b>装的时候提示「应用未安装 / 签名冲突」</b></summary>

旧的学习通没卸载干净。设置 → 应用管理 → 搜「学习通」→ 卸载 → 再装。
</details>

<details>
<summary><b>点「学习助手」没反应 / 找不到这一行</b></summary>

入口在「专题 / 合集」列表里，往下翻一屏；没登录不显示，先登录。
</details>

<details>
<summary><b>答题没反应</b></summary>

先看「模型 / API」里「测连接」通不通；再看「自动答题」里「作业」「随堂」两个开关有没有打开。
</details>

<details>
<summary><b>智能体下载下来是个网页 / 打不开</b></summary>

curl 必须带 `-L`（跟随 302）。GitHub 的二进制实际落在 `release-assets.githubusercontent.com`，
不跟随跳转只会拿到一行 HTML。
</details>

---

## 📂 仓库内容

| 路径 | 说明 |
|------|------|
| [download.json](download.json) | **机器可读下载清单（智能体优先读这个）** |
| [AI-DOWNLOAD.md](AI-DOWNLOAD.md) | 给智能体看的下载指引 |
| [INSTALL.txt](INSTALL.txt) | 使用说明（与 `install-guide.txt` 同一份） |
| [docs/features.txt](docs/features.txt) | 功能清单 |
| [docs/build-report.txt](docs/build-report.txt) | 构建报告 |
| [docs/acceptance.md](docs/acceptance.md) | 真机验收记录 |
| [docs/read-me-first.txt](docs/read-me-first.txt) | 优先阅读 |
| [checksums/SHA256.txt](checksums/SHA256.txt) | 校验值 |

> 仓库只放文档。APK 二进制走 Releases 分发。

---

## 🔗 相关

- **Pro 升级版**：QQ 群 `807195538`
- **最新版本**：[Releases](https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases)