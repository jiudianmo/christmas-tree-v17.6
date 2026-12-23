# 🎄 Christmas Tree v17.6.5

本仓库部署的是 **christmas-tree-v17.6-full** 单文件版本，已修复脚本加载顺序，并接入阿里云 OSS 共享图片。

**在线访问**：https://jiudianmo.github.io/christmas-tree-v17.6/

## 共享图片

- 点击页面里的“上传共享照片”，图片会压缩后上传到阿里云 OSS 的 	ree-photos/ 前缀，所有访客都会自动看到。
- 图片是公开的，任何访问页面的人都能上传；页面不提供删除共享图片的功能，请在阿里云 OSS 控制台管理。
- 存储桶：christmas-tree-shared-1906895688116312，地域：oss-cn-hangzhou。
- Bucket Policy 仅允许匿名读写/列举 	ree-photos/；AccessKey 不会写入网页。
- 仍会加载 MediaPipe WASM/手部模型和飞书字体；需要允许摄像头权限。
- 上游项目：[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)。