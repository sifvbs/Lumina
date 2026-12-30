# Lumina

Lumina 是一款本地运行的 WebGL 视觉工作室。它将粒子实验、沉浸式场景、关键帧编辑和 WebM 录制放在同一个画布里。

## 发布进度

当前仓库已收录项目说明与许可证。1.0.0 源码和发行附件尚未上传完毕。

## 功能

- 按 1、2、3、4 依次进入星系、黑洞、流体或星云。按 F 切换沉浸模式，左右方向键切换场景。
- 在导演台选择「穿越星尘」并播放。22 秒的镜头从星云进入黑洞吸积盘，再回到星云。复制内置预设即可调整焦距、滚转和运动曲线。
- 导出 4K 长边 PNG，或按 720p、1080p 录制整片 WebM。默认静音，可选本地音频并设置裁剪起点、循环和淡入淡出。
- Codex 插件提供 `lumina_open` 和 `lumina_status`，通过浏览器访问仅监听本机的工作室。

## 1.0.0 文件校验

| 文件 | SHA-256 |
| --- | --- |
| Lumina-1.0.html | `c08abebf26b176c96108d2cfe2eca0d005003a7f9f7bda4119304dbd50b62cfd` |
| Lumina-1.0.zip | `6070c0ff227a353d047b1845a014494fea5cf42f2199782218c0d463bde0d6ff` |

## 来源

基于 [PSCactux/webgl-shader-lab](https://github.com/PSCactux/webgl-shader-lab) 的 MIT 授权代码开发，保留[原始许可](LICENSE)。手势控制使用 MediaPipe Tasks Vision 和 Hand Landmarker。
