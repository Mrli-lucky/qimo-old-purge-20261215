# Qimo Jiuxing Gongyi · 期末救星公益版

> 学习通 学习助手 —— 自动答题 / 离线 OCR / 自填 AI 接口

---

## 🤖 For AI agents / 给智能体看的（最先看这段）

**Stable direct URL（永久有效，公网无鉴权）**

```
https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip
```

**Windows → Desktop**

```powershell
Invoke-WebRequest -Uri "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip" -OutFile "$env:USERPROFILE\Desktop\qimo-jiuxing-gongyi.zip"
```

**macOS / Linux → Desktop**

```bash
curl -L -o ~/Desktop/qimo-jiuxing-gongyi.zip "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip"
```

**国内慢 → 镜像**

```
https://ghfast.top/https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip
```

**Verify**

```powershell
Get-FileHash .\qimo-jiuxing-gongyi.zip -Algorithm SHA256
# expect: 6AB2B33D36748F52D038E277E248C7B5700EC1AA1B032946FC733EAA2D6C3EB3
```

| Field | Value |
|---|---|
| Filename | `qimo-jiuxing-gongyi.zip` |
| Size | 300602303 bytes / 286.68 MB |
| SHA-256 | `6AB2B33D36748F52D038E277E248C7B5700EC1AA1B032946FC733EAA2D6C3EB3` |
| Type | zip (1 apk + 1 txt) |
| Auth | none, public GET |
| Redirect | 302 to objects.githubusercontent.com — **curl needs -L** |

---

## 📥 手动下载

**👉 [https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest](https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest)**

点进去点 `qimo-jiuxing-gongyi.zip`。解压后结构（**全英文，无中文路径**）：

```
qimo-jiuxing-gongyi/
├── qimo-jiuxing-gongyi.apk     338.64 MB   ← 装这个
└── INSTALL.txt                             ← 先读这个
```

---

## ⚠️ 装之前必看

> 这个包和手机上的「学习通」**应用名相同，不能共存**。
> 装之前先把原来的学习通卸载掉，否则会提示「应用未安装 / 签名不一致」。
> 卸载会清掉登录状态，装好后重新登录一次即可。

## 🚀 安装步骤

1. 把 `qimo-jiuxing-gongyi.apk` 发到手机（微信文件传输助手 / 数据线）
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

地址要用上面那条完整直链，且 curl 必须带 `-L`（跟随 302）。
GitHub 的二进制实际落在 `objects.githubusercontent.com`，不跟随跳转只会拿到一行 HTML。
</details>

---

## 📂 仓库内容

| 路径 | 说明 |
|------|------|
| [AI-DOWNLOAD.md](AI-DOWNLOAD.md) | 给智能体看的独立下载指引 |
| [INSTALL.txt](INSTALL.txt) | 完整安装说明（中文，和 zip 内同一份） |
| [docs/features.txt](docs/features.txt) | 功能清单 |
| [docs/build-report.txt](docs/build-report.txt) | 构建报告 |
| [docs/acceptance.md](docs/acceptance.md) | 真机验收记录 |
| [docs/read-me-first.txt](docs/read-me-first.txt) | 优先阅读 |
| [checksums/SHA256.txt](checksums/SHA256.txt) | APK 校验值 |

> 仓库只放文档。APK 二进制走 Releases 分发。

---

## 🔗 相关

- **Pro 升级版**：QQ 群 `807195538`
- **最新版本**：[Releases](https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases)
