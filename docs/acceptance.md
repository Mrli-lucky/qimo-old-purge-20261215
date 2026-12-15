# 公益版 真机验收记录

- 时间：2026-12-15 01:02 CST
- 设备：vivo V2408A（PD2408）/ Android 16 / SDK 36 / arm64-v8a
- 包：`com.chaoxing.mobile` 7.0.6（versionCode 10997）
- APK：`E:\xxt\gongyi\out\期末救星-公益版.apk`
- SHA-256：`30c52376a8bd3225550043f8ba2c5f067dfd20ee5448c96120dd7017aa7cdd15`
- 签名：`gongyi.jks`（v1/v2/v3 全过）

---

## 一、安装

```
原包签名 e3cf82b2（成品版） → adb uninstall → Success
adb install 期末救星-公益版.apk → Success（61s）
```

## 二、启动与引擎（logcat 原文）

```
I KSN     : INJECT start ctx=com.chaoxing.mobile.AppX isAct=false
I KSN     : INJECT boot built appjs len=372305 b64=496408 cfgB64=172
I KSN-LIC : 194z0w boot fam=8C19 bind=__UNBOUND__ lock=
I KSN     : BOOT host=7.0.6 Application.onCreate → KSN 引擎已挂 (全生命周期 + 笔记入口)
I KSN     : PROV onCreate → KSN boot 触发
I KSN-MON : start monitor service
I KSN-MON : monitor service started (常驻)
```

判定：

- `appjs len=372305` = 原始 369,893 + 公益版补丁 2,412 字节 → **跑的就是切过的 app.js**
- `bind=__UNBOUND__` = 没有卡密绑定，符合公益版不接付费体系
- 只有 `monitor service started`，**没有** `后台自动签到循环已启` → 60s/3s 两个签到循环确实不启动
- 全程 0 条 `FATAL EXCEPTION` / 0 条 ANR

## 三、入口与界面（uiautomator + 截图）

入口注入正常：

```
I KSN: entry row 已注入 专题页 (h=256) → 打开 KSN 设置
I KSN: entry row -> KsnSettingsActivity
topResumedActivity=com.chaoxing.mobile/com.ka.ksn.KsnSettingsActivity
```

设置页逐屏滚动 + uiautomator 全量取文本，结果：

| 检查项 | 结果 |
|---|---|
| 「签到 (随地签)」分区 | **不存在**（页面从「后台保护」直接到「检测更新/版本」） |
| 签到类关键词（签到/人脸签到/二维码/手势/定位） | 命中 **0** 处 |
| 「考试」分科开关 | **不存在**（自动答题分区只剩 作业 / 随堂练习） |
| 「自动交卷」「后台自动作答并提交」「交卷完成后自动后退」 | **不存在** |
| 「切屏脱敏」 | **不存在** |
| 「考试伪装」「考试高版本伪装」 | **不存在** |
| 保留项 | 作业（开）· 随堂练习（开）· 串联作业 · AI复查 · 深度思考 · 连贯上下文 · 屏幕常亮 · 熄屏保活 · 思考档位 |

证据文件：

- `logs/ev_autoanswer.png` —— 自动答题分区：只有 作业/随堂，考试与交卷类全无
- `logs/ev_bottom.png` —— 页面底部：后台保护 → 检测更新 → 关于，**没有签到分区**
- `logs/phone_15.png` —— 设置页首屏
- `logs/ui_p1.xml` ~ `ui_p4.xml`、`ui_sec.xml` —— 逐屏无障碍树原始 dump
- `logs/settings_texts.txt` —— 全页文本并集（31 条，无一条含签到/考试/交卷/切屏/伪装）
- `logs/logcat_ksn.txt` —— KSN 相关日志 237 行全存档

## 四、本次没验到的

1. **真实作业页是否照常自动答题** —— 手上没有课程任务，需你在有作业的课里点一次，看是否自动扫描/填答案。
2. **真实考试页是否完全不动** —— 同上，需要一个考试。判据：进考试页后 logcat 不应出现 `scanned N q`，也不应有 `INJECT ... exam` 注入。
3. **签到服务器侧确认** —— 现在客户端连 `mobilelearn` 的入口已经全掏空，理论上一条请求都发不出去；想彻底坐实，可在抓包侧看 10 分钟内有无 `/pptSign/`。

## 五、副作用（已发生，需知晓）

- 卸载成品版 → 学习通登录态丢失（已自动恢复登录）
- 成品测试卡的设备码随签名变化而变（`android_id` 绑定签名）→ 以后重装成品版需后台**「换绑」**
- 公益版与成品版签名不同，二者与官方学习通**三选一**，不能共存