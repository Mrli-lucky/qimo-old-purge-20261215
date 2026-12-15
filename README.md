# 期末救星 · 公益版

> 学习通（超星）学习助手 —— 自动答题 / 离线 OCR / 自填 AI 接口

---

## 📦 发行版就一个文件

**👉 [点这里下载](https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest)**

下载 `qimo-jiuxing-gongyi.zip`（286.68 MB），解压出来就是这两个：

```
期末救星公益版.apk     338.64 MB   ← 装到手机上
使用说明.txt           3 KB         ← 先读这个
```

没有别的文件，不用挑。

**直链：**
```
https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip
```

---

## 🤖 给智能体用的一句话

> 帮我把 github 上 `Mrli-lucky/qimo-jiuxing-gongyi` 的发行版下到 D 盘

机器可读清单：[`download.json`](download.json) · 详细指引：[`AI-DOWNLOAD.md`](AI-DOWNLOAD.md)

| 项 | 值 |
|---|---|
| 资产数量 | **1 个**（没有选择困难） |
| 文件名 | `qimo-jiuxing-gongyi.zip` |
| 大小 | 300602237 字节 |
| SHA-256 | `F21BE4C42E4160B6F8BBBDACC35395AF1230870974800DF46E8B6C8DF5387BE8` |
| 认证 | 无，公网 GET |
| 重定向 | 有，302 → `release-assets.githubusercontent.com`，**curl 必须带 `-L`** |
| 解压后 | `期末救星公益版.apk` + `使用说明.txt`，根目录直出，无子文件夹 |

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
| [download.json](download.json) | **机器可读下载清单** |
| [AI-DOWNLOAD.md](AI-DOWNLOAD.md) | 给智能体看的下载指引 |
| [INSTALL.txt](INSTALL.txt) | 使用说明（与压缩包内同一份） |
| [docs/features.txt](docs/features.txt) | 功能清单 |
| [docs/build-report.txt](docs/build-report.txt) | 构建报告 |
| [docs/acceptance.md](docs/acceptance.md) | 真机验收记录 |
| [docs/read-me-first.txt](docs/read-me-first.txt) | 优先阅读 |
| [checksums/SHA256.txt](checksums/SHA256.txt) | 校验值 |

---

## 🔗 相关

- **Pro 升级版**：QQ 群 `807195538`
- **最新版本**：[Releases](https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases)