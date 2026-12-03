# 剧灵 AI · 自由画布原型站点

托管「自由画布高保真交互原型 V0.4」，供团队通过固定 URL 访问，替代反复发送 HTML 文件。

## 内容

- `index.html` — 自由画布高保真交互原型（自包含单文件，无外部依赖）

## 唯一数据源

站点文件是从下面这个源文件复制来的，**源文件才是编辑入口**：

```
/Users/vdus/Documents/产品文档/剧灵-自由画布需求分析/原型/剧灵自由画布原型-V0.4-高保真交互版.html
```

## 更新并发布

改完源文件后，在本目录执行：

```bash
cp "/Users/vdus/Documents/产品文档/剧灵-自由画布需求分析/原型/剧灵自由画布原型-V0.4-高保真交互版.html" index.html
git add index.html && git commit -m "update: 自由画布原型" && git push
```

推送后约 1-2 分钟 Pages 生效，URL 始终不变。
