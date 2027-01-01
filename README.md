# 循环录 · LoopRec（官方发布与下载仓库）

> **1.8 MB 超轻量 · 100% 物理级零 `INTERNET` 联网权限 · 安卓防断电循环分段长录音工具（随身录音笔平替）**

- 🌐 **官方下载落地页与国产 ROM 保活指南**：**[https://changfubai.github.io/looprec/](https://changfubai.github.io/looprec/)**
- 📦 **V1.3.2 免费体验版直链（GitHub Pages CDN）**：**[LoopRec-v1.3.2-free-release.apk](https://changfubai.github.io/looprec/LoopRec-v1.3.2-free-release.apk)**
- 🏷️ **GitHub Releases 归档下载**：**[Releases / v1.3.2](https://github.com/changfubai/looprec/releases/tag/v1.3.2)**
- 🔑 **获取 Pro 终身离线激活码（早鸟 ¥5.99 一次性买断，无订阅）**：**[https://changfubai.github.io/looprec/#buy](https://changfubai.github.io/looprec/#buy)**
- 🛡️ **隐私政策与合规说明**：**[privacy-policy.html](https://changfubai.github.io/looprec/privacy-policy.html)**

---

## 核心特性

1. **100% 物理级零联网防泄密**：`AndroidManifest.xml` 显式剥离 `android.permission.INTERNET` 与 `ACCESS_NETWORK_STATE`，不集成任何第三方统计、广告或云端 SDK，从操作系统权限边界杜绝任何音频外传。
2. **ADTS 帧级流式落盘 + 麦克风礼让自愈**：手机没电自动关机或意外重启不损坏已录音频；来电或微信语音抢占麦克风期间自动静音留白并标注区间，释放后毫秒级无缝续录。
3. **定额循环覆盖 + 一键永久锁定重点**：空间满时仅自动清理最早的普通片段，点击星标或下拉通知栏标记的重点录音永久保留。
4. **双色人声声波 + 跳过空白最高 5 倍速 + 1 秒无损「仅导出说话声精华」**：按 `64ms` ADTS 帧边界直接无损拼接纯人声片段（无需重编码等待），一键分享至豆包、通义听悟或本地 Whisper 秒出文字纪要。
5. **纯本地 ECDSA (P-256) 离线激活**：基础循环录音、防断电与跳过空白完全免费无广告；Pro 高阶功能采用纯本地公钥离线验签解锁，零服务器依赖，换机可重复粘贴激活。

---

## V1.3.2 安装包安全与零联网权限校验

- **文件名**：`LoopRec-v1.3.2-free-release.apk`（`1,831,105` 字节，Android 8.0+ / API 26+）
- **APK SHA-256**：`a2461e3f97fe3b69511dc01945fc1b55529f20509e50e51bed79668097de6b67`
- **签名证书 SHA-256 指纹**：`830f46b1e86c6c18c4e9c8673c2308b2c080f7a6a6aff42a9363117d6ebc60bd`

可使用 Android SDK `aapt2` 自行核验权限清单（确认无 `android.permission.INTERNET`）：

```bash
sha256sum LoopRec-v1.3.2-free-release.apk
aapt2 dump permissions LoopRec-v1.3.2-free-release.apk
```
