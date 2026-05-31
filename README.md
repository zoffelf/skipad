# SkipAd — 开屏广告自动跳过 App

> 完全离线运行，无需联网，基于 Android 无障碍服务（Accessibility Service）

---

## 一、如何获取 APK（通过 GitHub Actions 免费构建）

### 步骤 1：注册/登录 GitHub
访问 https://github.com ，注册一个免费账号（或使用现有账号）

### 步骤 2：创建仓库并上传代码
1. 点击右上角 "+" → "New repository"
2. 仓库名随意，如 `skip-ad`，选 **Private（私有）**，点击创建
3. 点击 "uploading an existing file"，把 **SkipAd 文件夹里所有内容** 拖进去
4. 点击 "Commit changes" 提交

### 步骤 3：等待自动构建
- 上传完成后，GitHub Actions 会**自动开始构建**（约 3~5 分钟）
- 点击页面顶部 "Actions" 标签，可以看到构建进度
- 出现绿色 ✅ 表示构建成功

### 步骤 4：下载 APK
1. 在 Actions 页面点击最新一次构建记录
2. 页面底部找到 **Artifacts（产物）** 区域
3. 点击 `SkipAd-debug-apk` 下载压缩包
4. 解压得到 `app-debug.apk`，传到手机安装即可

---

## 二、手机安装与使用

### 安装
1. 将 APK 传到手机（微信文件传输助手 / USB / 蓝牙均可）
2. 打开文件管理器，找到 APK，点击安装
3. 若提示「未知来源」，去「设置 → 安全 → 允许安装未知应用」开启

### 使用（必须授权无障碍服务）
1. 打开 App「开屏广告跳过」
2. 点击 **「去开启无障碍服务（必须）」**
3. 在系统设置中找到「开屏广告自动跳过服务」，打开开关
4. 返回 App，状态变为绿色 ✅ 即表示服务运行中
5. 之后打开任意 App，遇到开屏广告会自动点击跳过！

---

## 三、工作原理

```
手机打开 App
    ↓
系统发出 AccessibilityEvent（窗口内容变化）
    ↓
SkipAdService 扫描页面所有节点
    ↓
匹配关键词：跳过 / Skip / 关闭广告 / 秒后跳过 ...
或匹配 Resource ID：btn_skip / tv_skip / splash_skip ...
    ↓
找到按钮 → 模拟点击（ACTION_CLICK 或坐标手势）
    ↓
广告消失，自动进入 App 主界面
```

**完全离线**：整个过程在手机本地完成，无任何网络请求。

---

## 四、常见问题

**Q：为什么要开无障碍服务？能不开吗？**
A：无障碍服务是唯一合法的方式让第三方 App 读取其他 App 的页面结构。不开则无法工作。这是 Android 官方 API，非常安全。

**Q：某些 App 的广告跳不掉怎么办？**
A：可以在 App 里「自定义关键词」中添加该 App 的跳过按钮文字，保存后立即生效。

**Q：会影响手机性能吗？**
A：不会。无障碍服务仅在窗口内容变化时触发，开销极小。

**Q：MIUI / 鸿蒙 上有问题？**
A：部分系统会限制无障碍服务后台运行，建议在「电池 → 省电策略」中对本 App 选择「不限制」。

---

## 五、内置关键词列表

中文：跳过、跳过广告、关闭广告、关闭、跳过片头、跳过开屏、广告跳过、秒后跳过、s跳过

英文：skip、skip ad、skip ads、close ad、skip now、skip intro、dismiss

Resource ID：btn_skip、tv_skip、iv_skip、ad_skip、splash_skip、close_ad 等

---

*MIT License · 仅供个人使用 · 不收集任何数据*
