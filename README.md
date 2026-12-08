# Christmas Tree v17.6

Grand Luxury Tree v17.6.5 —— 3D 圣诞树互动页面（Three.js）。

在线访问：<https://YOUR_USERNAME.github.io/christmas-tree-v17-6/>

## 功能

- 3D 圣诞树、飘雪、粒子与光效
- 摄像头手势识别（MediaPipe Hands）
- 照片上传与展示（本地浏览器存储，不上传服务器）
- 自定义背景音乐

## 说明

- 摄像头手势需要 HTTPS 环境，GitHub Pages 天然支持，直接打开即可。
- 照片与音乐通过浏览器 IndexedDB 存在你自己的设备上，不会上传到任何服务器。
- 字体来自 Google Fonts，Three.js 来自 jsDelivr CDN，手势模型来自 Google Storage。
  国内网络下字体或手势模型可能加载较慢，不影响 3D 圣诞树主体效果。

## 本地运行

```bash
python -m http.server 8123
# 打开 http://127.0.0.1:8123/index.html
```
