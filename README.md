# BlueOS 闹钟（vivo WATCH GT 2）

一个使用 BlueOS 系统闹钟 API 的手表端闹钟，面向 **vivo WATCH GT 2 / BlueOS 3 / 432×514 方屏**。

## 特点

- 打开时显示系统闹钟 API 可用状态；设置失败会显示错误码（诊断用）

- 使用 `@system.alarm` 的 `alarm.setAlarm` 添加系统闹钟
- 支持设置小时/分钟、每天重复、震动
- 支持自定义铃声：把音频文件打包进 RPK，通过 `ringtone` 传给系统闹钟
- 内置一段 60 秒原创大音量电子闹钟音乐
- “试听”按钮用 `@system.audio` 播放内置铃声
- “1分后”按钮可以快速测试闹钟和铃声

> 注意：系统闹钟由手表系统负责响铃，即使这个快应用退出也会响；添加闹钟时系统会弹确认框，需要点允许。
> BlueOS 没有让第三方应用直接修改系统闹钟界面/音量的 API；如果手表闹钟音量本身很低，请先在手表设置里把闹钟音量调到最大。

## 安装

1. 手机安装 **OrbitV / 蓝河助手**
2. 打开 **本地安装**
3. 选择构建出的 `.rpk`，推送到手表
4. 手表应用列表里打开 **BlueOS 闹钟**

## 自定义铃声

当前内置 `src/assets/alarm.mp3`（60 秒、原创电子闹钟旋律）。

要换成自己的歌：

- 把自己的 MP3 放到 `src/assets/alarm.mp3`（覆盖），重新构建即可
- 或者把 MP3 发给开发者，由开发者重新打包

MP3 建议 44.1kHz；手表系统支持 MP3 音频。

## 构建

使用官方 BlueOS Studio 自带的 `blueos-pack`（`tools/fetch-toolchain.sh` 从官方 dmg 提取）。

GitHub Actions 会下载 BlueOS Studio 2.2.1、提取工具链、执行 `jax build`，并把 `.rpk` 发布到 Release。

## 限制

- `@system.alarm` 需要手表支持系统闹钟能力（API 1040+）
- 部分固件可能禁止第三方应用设置系统闹钟；失败时应用会显示错误码
- 自定义铃声是打包在 RPK 里的文件，不能在应用内随意选手机上的歌
- 手表扬声器音量有限；建议把系统闹钟音量调到最大

## 目录

```
package.json
src/
  manifest.json
  app.ux
  assets/
    preview.png
    alarm.mp3
  pages/Home/index.ux
tools/fetch-toolchain.sh
```
