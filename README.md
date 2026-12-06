# AIR GESTURE Android prototype

目标设备：Redmi Note 13 5G / HyperOS 3 / Android 15。

## 当前原型包含
- 前置摄像头预览（CameraX）
- MediaPipe Hand Landmarker 本地识别入口
- 基础手势分类（张掌、握拳、捏合、单指、两指）
- 可拖动的悬浮识别状态窗
- 从主界面显示/隐藏悬浮窗

## 重要：模型文件
本项目不附带 MediaPipe 模型二进制文件。首次运行前下载官方 Hand Landmarker 模型：

https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task

将下载的 `hand_landmarker.task` 放到：
`app/src/main/assets/hand_landmarker.task`

## 用 Android Studio 构建
1. 在电脑安装 Android Studio（建议稳定版）及 Android SDK 35。
2. 解压项目，Android Studio 选择 Open，打开 `AirGesture_Android` 文件夹。
3. 等待 Gradle Sync 完成。
4. 下载模型并放入 assets 目录。
5. 连接手机，开启开发者选项和 USB 调试。
6. 点击 Run，或使用 Build > Build APK(s)。
7. APK 通常位于 `app/build/outputs/apk/debug/app-debug.apk`。

## 手机首次使用
1. 安装 APK。
2. 授予摄像头权限。
3. 点击“显示 / 恢复悬浮手势窗”，按系统提示允许显示在其他应用上层。
4. 悬浮窗显示当前识别结果；点击“隐藏”只关闭悬浮窗。
5. 返回应用可再次显示悬浮窗。

## 当前原型边界
- 这是第一阶段源码原型，不是已编译、已在 Redmi 真机验证的 APK。
- 当前悬浮窗显示识别结果，不在悬浮窗内重复显示摄像头视频；摄像头预览在应用主界面。
- 当前识别器采用 IMAGE 模式与轻量启发式分类，性能和阈值需要在目标手机实测调优。
- 目前没有接入无障碍系统操作，识别结果不会自动触发返回、点击、滑动或音量操作。
- 若模型未放入 assets，应用无法完成识别。
- 相机分析代码是原型实现，需在目标机进行兼容性与性能测试后再用于长期运行。
- 悬浮窗服务目前随主应用进程运行；正式版本应升级为带常驻通知的前台服务，并加入明确的停止控制。
