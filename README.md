# 词族训练场 · 手机 App（PWA）

这个文件夹就是一个完整的、可安装到手机主屏幕的网页 App（PWA）：

| 文件 | 作用 |
|---|---|
| `index.html` | 整个 App（6026 词词库、全部练习（含口译）、随身听都在里面） |
| `manifest.webmanifest` | App 名称、图标、全屏启动方式 |
| `sw.js` | 离线缓存：装好后断网也能打开 |
| `icon-180/192/512.png` | 主屏幕图标 |

## 1. 发布到网上（任选一种，都免费）

PWA 必须通过 **https** 地址打开才能安装和离线使用。

**A. Netlify Drop（最快，不用注册命令行）**
1. 打开 https://app.netlify.com/drop
2. 把整个 `pwa` 文件夹拖进去，几秒后得到一个 `https://xxx.netlify.app` 地址。

**B. GitHub Pages**
1. 在 GitHub 新建一个仓库（例如 `lexis`），把本文件夹里的所有文件上传到仓库根目录。
2. 仓库 Settings → Pages → Source 选 `main` 分支、根目录，保存。
3. 一两分钟后地址为 `https://<你的用户名>.github.io/lexis/`。

## 2. 安装到手机

- **iPhone（Safari）**：打开上面的地址 → 底部“分享”按钮 → “添加到主屏幕”。
- **Android（Chrome）**：打开地址 → 右上角菜单 → “安装应用”或“添加到主屏幕”。

之后从主屏幕图标启动，就是全屏的 App，断网也能用。

## 3. 本机先试一下

```bash
cd pwa
python3 -m http.server 8000
# 电脑浏览器打开 http://localhost:8000
```
手机连同一个 Wi-Fi 访问 `http://<电脑IP>:8000` 可以预览页面，但不是 https，装不成离线 App。

## 4. 须知

- **进度存在手机浏览器里**，和 claude.ai 上的网页版、电脑上的版本互不相通。换设备用“导入与备份 → 复制备份 / 恢复”。
- **随身听用手机自带的语音引擎**。iPhone 可在“设置 → 辅助功能 → 朗读内容 → 声音”里下载更自然的英语（Samantha / Daniel 增强版）和中文语音。
- 网页朗读在锁屏或切到别的 App 后会暂停，随身听默认保持屏幕常亮。
- Claude 批改写作和 Claude 出例句只在 claude.ai 的网页版里可用；App 里写作用自评，句子填空只出带内置例句的词。
- 更新词库后重新生成本文件夹并重新上传；`sw.js` 里的 `VERSION` 会随之更新，手机下次联网打开时自动换成新版。
