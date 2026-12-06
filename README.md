# WaterWan 的个人站

站点地址：<https://waterwan.github.io/>

GitHub Pages 直接从 `main / root` 发布静态文件，保留根目录下的 `.nojekyll`，不需要自定义 Actions 工作流。

## 目录结构

代码按子页面划分，每个子页面独立放在自己的目录中：

- `index.html`、`assets/waterwan.svg`：个人站首页与图标
- `scripts/serve.mjs`：本地静态预览服务器
- `sanguo/`：[三国地名笺](sanguo/README.md)（<https://waterwan.github.io/sanguo/>），包含该子页面的页面、脚本、样式、数据、测试与说明文档
- `poe2/`：[POE2](poe2/README.md)（<https://waterwan.github.io/poe2/>），周二凌晨再更新

新增子页面时，新建一个独立子目录存放该页面的全部资源与文档，再将入口加到根目录 `index.html` 的目录和本 README 的子页面列表中。

## 本地预览与测试

需要 Node.js 20 或更新版本，不需要安装依赖：

```powershell
npm run dev
# 首页 http://127.0.0.1:4173/
# 三国地名笺 http://127.0.0.1:4173/sanguo/
# POE2 http://127.0.0.1:4173/poe2/

npm test
```

## 许可

仓库原创代码使用 MIT 许可（见 [LICENSE](LICENSE)）；各子页面引用的第三方数据许可见对应子目录。
