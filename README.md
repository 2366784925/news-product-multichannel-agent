# 热点运动新闻选品与多平台内容助手

在线 Demo：**[https://2366784925.github.io/news-product-multichannel-agent/](https://2366784925.github.io/news-product-multichannel-agent/)**

## 项目简介

本项目参考 Coze「News_Product_Multichannel」新闻选品与多平台内容工作流，并结合户外装备 RAG 商品库，包装成可交互的静态作品集 Demo。

Demo 内置 **10 条模拟热点运动新闻**，先展示关键词提取，再匹配 RAG 商品库中的 **24 条虚构户外装备样本**和演示商品链接，最后为每条新闻生成：

- 微博发布文案；
- 小红书图文方案；
- 短视频脚本；
- 对应商品链接列表。

> 数据声明：新闻为合成热点素材，商品、价格、参数和 `example.com` 链接均为虚构演示数据，不代表迪卡侬或任何真实品牌、库存、价格、功效与售后信息。

## Demo 功能

- 10 条运动热点新闻示例，覆盖徒步、露营、登山、多雨、低温、湿热、亲子露营等场景；
- 每条新闻展示提取后的关键词标签；
- 支持按标题、摘要、关键词和选题角度筛选；
- 基于新闻场景匹配 RAG 商品库中的演示商品；
- 商品卡片展示价格、场景、特点和演示链接；
- 微博、小红书、短视频三套内容方案切换；
- 文案一键复制；
- 响应式布局，适配桌面和手机。

## 参考 Coze 工作流

![Coze 多平台内容工作流](assets/coze-workflow-overview.jpg)

参考工作流主链路：

```text
开始 → top_news 新闻抓取 → 循环处理 → 结束
```

循环体内包含新闻安全与商品需求分析、知识库检索、微博文案、小红书图文、短视频发布包和多平台结果汇总。

![短视频发布包节点](assets/coze-short-video-node.jpg)

![新闻选品试运行](assets/coze-news-product-run.jpg)

## 内容生成口径

- 先判断新闻是否适合进入商品内容生产；
- 只使用知识库中的演示商品，不编造价格、库存、功效、销量或用户评价；
- 商品链接仅为 `example.com` 演示地址；
- 实际发布前需替换为授权新闻、合法商品数据和真实链接，并进行人工审核。

## 技术栈

Coze 工作流（参考） · RAG 知识库 · 关键词提取 · 大模型内容生成 · 原生 HTML/CSS/JavaScript · GitHub Pages

## 目录结构

```text
news-product-multichannel-agent/
├── index.html
├── README.md
├── .nojekyll
└── assets/
    ├── coze-workflow-overview.jpg
    ├── coze-short-video-node.jpg
    └── coze-news-product-run.jpg
```

## 本地运行

直接用浏览器打开 `index.html` 即可，页面数据已内联，不需要后端服务。

## 后续可补充

- 接入真实新闻 API 或手动维护新闻样本；
- 替换为授权商品库和真实商品链接；
- 导出 Coze 工作流 DSL；
- 增加内容生成评测、badcase 分类和人工复核记录；
- 补充真实平台发布结果或数据复盘。
