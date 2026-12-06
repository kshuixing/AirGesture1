# AIR GESTURE：只用手机构建 APK

## 重要说明
本项目当前是 V0.1 原型源码。此工作流尝试在 GitHub 云端编译调试 APK；它不代表完整版本已经实现。当前代码尚未实现后台持续摄像头识别、悬浮窗内实时视频以及无障碍系统控制。

## 只用手机的构建步骤
1. 在手机浏览器打开 https://github.com 并登录/注册账号。
2. 创建一个新的 Public 或 Private repository，名称例如 `AirGesture`。
3. 将本项目文件上传到仓库根目录（注意上传解压后的项目文件，不是只上传 ZIP）。
   - GitHub 手机网页对整目录上传不方便。可以在浏览器打开仓库的 `github.dev` 在线编辑器，使用文件树上传/创建文件；也可以使用手机端 Git 客户端上传整个解压目录。
4. 确认仓库根目录能看到 `app/`、`build.gradle.kts`、`settings.gradle.kts` 和 `.github/workflows/build-apk.yml`。
5. 打开仓库 Actions 页面，选择 `Build AirGesture APK`。
6. 点击 `Run workflow`，等待构建完成。
7. 打开成功的运行记录，在 Artifacts 中下载 `AirGesture-debug-apk`。
8. 解压下载的 artifact，得到 `app-debug.apk`，在手机上安装。

## 本地模型
GitHub Actions 会自动下载官方 MediaPipe Hand Landmarker 模型并放入 assets，不需要手动下载。

## 当前原型限制
- 本版本只提供应用内摄像头预览、初步手势分类和独立悬浮状态窗。
- 悬浮窗当前显示识别文字，不是摄像头实时视频预览。
- 隐藏悬浮窗目前是停止悬浮窗服务；相机识别仍由应用 Activity 生命周期管理，不能保证退到后台继续工作。
- 还未连接 AccessibilityService，因此不会执行返回、点击、滑动、音量等系统动作。
- 构建成功只代表 APK 可安装，不代表上述尚未实现的功能已完成。
- 首次安装后需要授予摄像头权限和悬浮窗权限。

## 隐私
摄像头图像在设备本地处理；该原型没有上传摄像头帧的业务代码。安装 APK 前请只使用自己信任的构建产物。
