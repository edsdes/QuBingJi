<p align="center">
  <img src="docs/banner.webp" width="100%" alt="去冰机 · 让每次打开，更清静">
</p>

<p align="center">
  <strong>去冰机帮你自动跳过安卓应用的开屏广告</strong><br>
  <sub>Android 8.0+ · 无联网权限 · 无需 Root · 不占用 VPN</sub>
</p>

<p align="center">
  <a href="https://github.com/edsdes/QuBingJi/releases/download/v0.4.13/QuBingJi-v0.4.13.apk"><img src="docs/download.svg" width="246" alt="下载去冰机安卓版 APK，v0.4.13"></a>
</p>

<p align="center">
  <a href="#安装与开启">安装指南</a>　·　<a href="https://github.com/edsdes/QuBingJi/releases">版本记录</a>　·　<a href="PRIVACY.md">隐私与权限</a>
</p>

## 安装与开启

1. **安装应用**　用安卓手机[下载 APK](https://github.com/edsdes/QuBingJi/releases/download/v0.4.13/QuBingJi-v0.4.13.apk) 并打开。同签名旧版可直接覆盖升级，原有记录和设置会保留。
2. **开启守护**　打开去冰机，在「防护」页开启「自动跳过开屏广告」，阅读用途说明。
3. **手动授权**　在系统无障碍设置中开启「去冰机 · 开屏跳过」。返回应用，页眉显示 **守护中** 就可以了。

> [!TIP]
> 如果新手引导也被跳过了，在「应用规则」里点对应的应用，选 **仅明确广告**。其他应用的设置不受影响。

## 按应用调整识别方式

从「应用规则」或「处理记录」点应用名称，就能选择识别模式。

| 模式 | 适合什么情况 |
| :--- | :--- |
| **跟随全局** | 默认选择，沿用防护页的设置。 |
| **标准** | 只使用控件自身的点击操作，避免模拟触摸。 |
| **强力** | 跳过按钮藏在图标或多层控件里，需要增强识别。 |
| **仅明确广告** | 保留普通的「跳过」按钮，只处理有明确广告标识的目标。 |
| **停用** | 暂停一个应用。再次打开右侧开关，会恢复之前的模式。 |

**想知道为什么没跳过？** 在该应用的规则里开启「10 分钟诊断」，正常打开目标应用，再回到去冰机查看结果。诊断只在内存里保留最近一次观察的结论，可随时清除。

## 使用小贴士

<details>
<summary><strong>手机提示「受限设置」，怎么办？</strong></summary>

先确认下载来源，了解[无障碍服务会读取哪些内容](PRIVACY.md)，再根据系统提示决定是否允许。不同手机的入口会有差异，可参考 [Android 受限设置说明](https://support.google.com/android/answer/12623953)。

</details>

<details>
<summary><strong>权限开着，为什么偶尔没有跳过？</strong></summary>

点页眉的星形状态标记，检查无障碍服务是否已连接。遇到后台中断时，可按需开启「设置 → 后台稳定模式」。部分自绘广告、没有可访问按钮的界面和视频贴片可能无法处理。

</details>

<details>
<summary><strong>在哪里看七天统计、清除记录或切换深色主题？</strong></summary>

「处理记录」显示近七天的成功次数。连续两次完整检查都没再看到目标按钮，才计入成功。每日统计从 0.4.13 开始，升级前的累计次数保留。点应用名称可以单独清除该应用的记录。

打开「设置 → 外观」，可选原版浅色、深色雪宫或跟随系统。冰霜过渡可以单独关闭。

</details>

<details>
<summary><strong>下载哪个文件？如何核对安装包？</strong></summary>

在 [v0.4.13 发布页](https://github.com/edsdes/QuBingJi/releases/tag/v0.4.13) 选择 `QuBingJi-v0.4.13.apk`。GitHub 自动生成的 ZIP 和 TAR.GZ 只含说明文件。应用源代码未公开。

包名为 `cn.local.jingqi`。下载 [SHA-256 校验文件](https://github.com/edsdes/QuBingJi/releases/download/v0.4.13/SHA256.txt)，与本地安装包的摘要比对。

```text
c286dd0e904d1562d8a192f62cf66a16e07ab4edcff41a487a9351f46b196dda
```

</details>

---

<sub>去冰机为独立制作的非官方应用，与原神、HoYoverse 无隶属或合作关系。可选启动封面来自[《原神》官方海报](https://www.hoyolab.com/article/45605535)。图标、头像、战斗插画与本页横幅参考[角色立绘](https://www.hoyolab.com/article/47339559)等素材，使用 AI 辅助绘制。相关角色和原画权利归各自权利人所有。</sub>
