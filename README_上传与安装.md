# 手机版（PWA）上传与安装说明

## 包里有什么
- `index.html`：精简版工作台（记录做题 / 正确率曲线 / 番茄钟 / 三主题 + 夜间模式）
- `manifest.webmanifest`、`sw.js`：PWA 配置与离线缓存
- `apple-touch-icon.png`、`icon-192.png`、`icon-512.png`：主屏幕图标（必须放在仓库根目录，不能漏传）

> 已去掉「项目 / 收入档案」，三张插画仍内嵌在 HTML 中；做题数据只存在手机浏览器的 localStorage，不随页面服务器保存。

## 本地预览（可选）
电脑上进入本文件夹，运行：`python -m http.server 8000`，浏览器打开 `http://localhost:8000` 查看。

## 上传到静态托管（任选其一）
1. **Netlify Drop**：登录 Netlify → Drop 页面 → 把本文件夹（或 `手机版-上传用.zip` 解压后的文件）拖进去 → 得到 HTTPS 网址。
2. **GitHub Pages**：新建仓库 → 上传本文件夹内全部文件到仓库根目录 → Settings → Pages → 选择 main 分支 → 得到 HTTPS 网址。
3. 其他支持静态文件的托管（Cloudflare Pages、Vercel 等）也可以，只要能直接访问 `index.html` 即可。

## iPhone 安装
1. 用 **Safari** 打开托管后的网址（不要用微信内置浏览器）。
2. 点底部「分享」→「添加到主屏幕」。
3. 回到桌面点图标打开 → 全屏独立窗口，首次加载后可由 service worker 离线使用。

## 注意
- 页面必须通过 HTTPS 访问才能启用 service worker 离线缓存（托管平台默认提供 HTTPS）。
- 做题记录仅保存在**这台手机的这个浏览器/PWA** 中；换设备或清数据前请用工作台里的「导出数据」备份 JSON，再在新设备「导入数据」。
- 插画来自小红书，仅个人自用；如仓库公开，请注意图片版权不要公开传播。
