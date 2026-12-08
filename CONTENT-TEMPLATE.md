# 文章发布与内容维护模板（jichango.cc）

在 Typecho 后台（`/admin/write-post.php`）发布新文章时，建议沿用以下结构与自定义字段规范，以保持全站 SEO/GEO 一致性与可维护性。

## 一、后台自定义字段填写规范

| 字段名 | 说明 | 示例 |
| :--- | :--- | :--- |
| `seo_title` | 独立 SEO 标题（留空则用文章标题） | `XX 机场实测：晚高峰延迟与套餐性价比评估` |
| `seo_description` | Meta Description（80–150 字） | `基于晚高峰实测记录 XX 机场的香港、日本节点速率、丢包率及套餐倍率…` |
| `cover_image` | 封面图路径（建议 1200×630） | `/usr/uploads/images/xx-airport-review.webp` |
| `cover_alt` | 封面图 Alt 描述文本 | `XX 机场晚高峰节点测速与延迟对比图` |
| `cover_caption` | 封面图下方图注 | `采样环境：电信 500M，测试时段 20:30–22:30` |
| `source_info` | 信息来源 / 核验依据 | `服务商公开套餐页 + 连续 3 日晚高峰采样` |
| `last_verified` | 最近核对日期（YYYY-MM-DD） | `2026-12-08` |
| `price_range` | 参考价格区间 | `¥20–¥48 / 月` |
| `node_regions` | 节点覆盖地区 | `香港、日本、新加坡、台湾、美国` |
| `protocol_support` | 支持协议 | `Shadowsocks / Trojan / VLESS / Hysteria2` |
| `service_status` | 当前服务状态 | `正常运营 / 套餐有调整 / 待复核` |

## 二、通用 Markdown 正文模板

```markdown
开篇用 2–3 句话直接回答核心问题（适合搜索引擎与生成式搜索提炼摘要），自然包含核心主题如「首选机场推荐」或具体场景。

## 一、核心定位与适用人群

说明该服务或方案适合哪类网络环境、预算范围和主要用途。

## 二、关键参数与方案对比

| 维度 | 方案 A | 方案 B | 说明 |
| :--- | :--- | :--- | :--- |
| 参考月付 | ¥XX | ¥XX | 以官方最新页面为准 |
| 线路类型 | BGP 中转 | IEPL 专线 | — |
| 节点倍率 | 1x | 1x / 2x | 注意高倍率节点说明 |
| 支持协议 | Trojan / SS | VLESS / Hy2 | 建议使用标准订阅客户端 |

## 三、实际使用体验与注意事项

分点记录晚高峰稳定性、流媒体/工具可达性及潜在限制。

## 四、常见问题解答（FAQ）

### 问题 1：……？
给出简明、可核查的回答。

## 五、相关站内参考

- [首选机场推荐栏目](/category/airport-recommend/)
- [客户端订阅导入教程](/category/tutorials/)
```
