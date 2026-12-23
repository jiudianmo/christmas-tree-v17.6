# 🎄 Christmas Tree v17.6.5

本仓库部署的是 **christmas-tree-v17.6-full** 单文件版本（由用户提供），页面内嵌了 Three.js 和 MediaPipe 主库。

**在线访问**：https://jiudianmo.github.io/christmas-tree-v17.6/

## 说明

- 单文件页面：Three.js + MediaPipe Hands 手势控制。
- 已修复原 full 文件的问题：内联脚本原本位于 head，在 DOM 就绪前执行导致初始化失败并卡在 SYSTEM INITIALIZING；现已移到 </body> 前。
- 仍会加载 MediaPipe 的 WASM 和手部模型（jsdelivr、storage.googleapis.com）以及飞书字体；这些地址访问不了时手势初始化会失败，但页面仍可渲染。
- 需要允许摄像头权限。
- 上游项目：[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)。