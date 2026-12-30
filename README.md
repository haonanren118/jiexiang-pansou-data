# 杰翔精选 PanSou 资源清单

这是 PanSou 自定义插件 `jiexiang` 使用的公开资源清单，只包含片名、别名、简介、标签、夸克分享链接和更新时间，不包含 NAS 本地路径或任何账号信息。

- 插件原始地址：https://raw.githubusercontent.com/haonanren118/jiexiang-pansou-data/main/my_resources.json
- 清单条目：以仓库内 `my_resources.json` 为准。

## 在 PanSou 中启用

```bash
export ENABLED_PLUGINS=jiexiang,...
export JIEXIANG_LIB_URL=https://raw.githubusercontent.com/haonanren118/jiexiang-pansou-data/main/my_resources.json
```

插件会按标题、别名、标签匹配关键词，并返回对应的夸克分享链接。