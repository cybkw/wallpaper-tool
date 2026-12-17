# 手机壁纸小工具 V2

用一张照片或一组渐变配色，做一套搭配的手机锁屏和桌面壁纸。照片在浏览器本地处理，无需上传或登录。

**[在线使用](https://cybkw.github.io/wallpaper-tool/)** · [下载离线版（ZIP）](https://github.com/cybkw/wallpaper-tool/archive/refs/heads/main.zip) · [反馈问题](https://github.com/cybkw/wallpaper-tool/issues)

## 怎么用

1. **选底图。** 在「我的照片」里选择 JPG、PNG 或 WebP 图片，拖动任一预览或用滑杆调整缩放和取景。也可以切换到「渐变配色」，从六款主题中挑选，微调光斑或开关胶片颗粒。
2. **调整锁屏和桌面。** 在双屏预览中检查时钟和图标会遮住哪些内容。可以添加一条短句并调整位置，再单独调节桌面的亮度和虚化。模拟时钟和图标只出现在预览中。
3. **保存壁纸。** 选择导出尺寸，分别点击「保存锁屏 PNG」和「保存桌面 PNG」，再到手机的壁纸设置中应用。如果浏览器没有自动下载，点击「打开刚生成的 PNG」后保存图片。

预设尺寸为 1290 × 2796、1080 × 2400 和 1440 × 3200。自定义宽、高各支持 640–4096 像素的整数，高度须为宽度的 1.25–3 倍。

## 离线使用与开发

下载并解压 ZIP 后，用浏览器打开根目录里的 [index.html](index.html)，即可离线使用。也可以克隆仓库后打开同一个文件。

```sh
git clone https://github.com/cybkw/wallpaper-tool.git
cd wallpaper-tool
```

界面、样式和 Canvas 绘图逻辑都在这一个 HTML 文件中。修改后刷新浏览器即可预览，无需安装依赖、构建或启动服务。欢迎通过 [Issues](https://github.com/cybkw/wallpaper-tool/issues) 反馈问题，或提交 Pull Request。

## 开源许可

V2 源码和项目文档采用 [MIT 许可证](LICENSE)。`sample-asster/` 中示例图片的权利归各自权利人所有。
