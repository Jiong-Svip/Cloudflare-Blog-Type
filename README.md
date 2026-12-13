# Scroll Image Transitions

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Jiong-Svip/Cloudflare-Blog-Type)

一个纯静态的多图滚动过渡页面：滚动时图片之间以四种效果衔接，全部集成在一个 `index.html` 里，无构建、无依赖，可直接部署到 Cloudflare Pages、GitHub Pages 或任意静态托管。

## 四种样式

| 参数 | 样式 | 说明 |
| --- | --- | --- |
| `?type=1` | 虚化 Blur | 前图虚化放大、后图由虚变实 |
| `?type=2` | 消融 Noise Dissolve | WebGL 噪声遮罩，斑点状消融（默认） |
| `?type=3` | 叠化 Crossfade | 经典透明度交叉淡化 |
| `?type=4` | 粒子消散 Disintegration | 前图碎成粒子向右上飘散 |

页面底部有毛玻璃质感的极简切换器（虚 / 融 / 叠 / 粒），静止 1 秒自动隐藏，显隐动画跟随当前样式；点击即时切换不刷新，也可用键盘 `1`–`4`。切换后网址同步为对应的 `?type=`。

## 快速开始

点上方 **Deploy to Cloudflare** 按钮即可一键部署到你自己的 Cloudflare 账号（会先把仓库克隆到你的 GitHub，再连接 Cloudflare 完成部署）。也可以把 `index.html`、`manifest.json`、`images/` 一起部署到任意静态托管，例如 Cloudflare Pages 控制台拖拽上传。

本地预览（需要 HTTP 服务，浏览器不允许 `file://` 读取清单）：

```bash
python -m http.server 8000
# 打开 http://localhost:8000/
```

## 使用自己的图片

1. 把图片放进 `images/`（建议宽度 2560px 以内、JPG，十几二十张都没问题）
2. 在 `manifest.json` 的 `images` 列表里按展示顺序填写路径：

```json
{ "images": ["images/img-1.jpg", "images/img-2.jpg", "images/img-3.jpg"] }
```

仓库自带两张 SVG 渐变演示图，换成自己的照片时把清单改回图片路径即可。

页面会按滚动位置分段过渡，每张图先停留再过渡，并提前预加载后面的图片。

## 特性

- 单文件四引擎：DOM 渲染（虚化 / 叠化）+ WebGL 渲染（消融 / 粒子），WebGL 不可用时自动回退叠化
- 手机竖屏自动横屏全屏（舞台旋转 90°，转手机即正），首次触摸尝试全屏并锁定横屏
- 切换器 60% 透明度毛玻璃，高度克制，自动隐藏不挡画面
- 页面无任何文字，只有图片本身

## 改默认样式

打开 `index.html`，找到 `[1, 2, 3, 4].includes(qType) ? qType : 2`，把最后的 `2` 改成想要的数字即可。

## License

[MIT](LICENSE)
