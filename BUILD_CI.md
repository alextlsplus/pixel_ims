# 自助编译 Pixel IMS（GitHub Actions）

这是在你自己的 fork 上自动编译 APK 的说明。相对上游 `TakaiSaisei/pixel_ims`，
唯一的新增就是 `.github/workflows/build.yml` 一个文件，源码零改动，方便审计和同步上游。

## 关于"Pixel 8 Pro 专用"

该应用没有任何原生库（无 `.so`），编出来的 APK 与 CPU 架构无关，
同一个包在所有 Tensor Pixel（含 Pixel 8 Pro，Android 12→17）上都能运行。
因此没有、也不需要做"按机型/ABI 分开编译"。这份 CI 编出的通用包即适用于 Pixel 8 Pro。

## 怎么用

### 方式一：手动触发
仓库页 → **Actions** → 左侧 **Build APK** → **Run workflow**。
跑完后在该次运行页面底部 **Artifacts** 里下载 `PixelIMS-apk`（含 APK 和 .sha256）。

### 方式二：打标签发布（可在手机上直接下载）
```
git tag v1.1.1-mybuild
git push origin v1.1.1-mybuild
```
CI 会把 APK 作为 **Release** 发布，手机浏览器打开 Releases 页即可下载安装。

## 让它出"正式签名、可覆盖升级"的包（推荐）

不配密钥时，CI 出的是 debug 包：能装，但每次构建签名都不同，覆盖升级前可能要先卸载。
配上你自己的密钥后，签名固定，可以一直覆盖升级，而且这份签名完全由你掌控。

1. 本机生成一个密钥库（只需一次，妥善保管这个 .jks 文件和密码）：
   ```
   keytool -genkeypair -v -keystore pixelims.jks -alias pixelims \
     -keyalg RSA -keysize 2048 -validity 10000
   ```
2. 转成 base64：
   - Linux/macOS：`base64 -w0 pixelims.jks > pixelims.jks.b64`
   - Windows PowerShell：
     `[Convert]::ToBase64String([IO.File]::ReadAllBytes("pixelims.jks")) > pixelims.jks.b64`
3. 仓库 → **Settings** → **Secrets and variables** → **Actions** → 新建 4 个 secret：
   | 名称 | 值 |
   |---|---|
   | `KEYSTORE_BASE64` | 第 2 步那个 .b64 文件的全部内容 |
   | `KEYSTORE_PASSWORD` | 第 1 步设的密钥库口令 |
   | `KEY_ALIAS` | `pixelims` |
   | `KEY_PASSWORD` | 第 1 步设的密钥口令（没单独设就同库口令） |
4. 再跑一次工作流，得到的就是你自己签名的 release 包。

> 别把 .jks 或密码提交进仓库。密钥库一旦丢失，就无法再用同一签名覆盖升级。

## 验证下载完整性
Artifacts/Release 里都附了 `.sha256`。安装前可核对：
- Windows：`certutil -hashfile PixelIMS-xxxx.apk SHA256`
- Linux/macOS：`sha256sum PixelIMS-xxxx.apk`
