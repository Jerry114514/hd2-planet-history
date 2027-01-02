# hd2-planet-history

每颗星球的人数/血量/归属历史记录仓库。GitHub Actions 每 15 分钟从主站
[data.json](https://jerry114514.github.io/HD2-Galatic_war-Map/data.json) 抓取快照，
追加到 `history.json`（24 小时滚动窗口，无变化不记录——不产生空转 commit）。

主站星球详情页通过 GitHub Pages 拉取本仓数据渲染单星球趋势图。

## 数据格式

```json
{
  "_meta": {"updated_at": "...", "retention_hours": 24},
  "planets": {
    "259": [[epoch_ms, players, health, owner_id], ...]
  }
}
```

`owner_id`: 1=超级地球 2=终结族 3=机器人 4=光能者

## 访问

GitHub Pages: `https://jerry114514.github.io/hd2-planet-history/history.json`

## 授权范围

本仓按文件区分许可。[清单](REUSE.toml)列出的 2 个代码及工作流文件中的项目原创实现和[授权范围说明](LICENSING.md)的原创文字采用 [MITNC-1.1](LICENSES/LicenseRef-MITNC-1.1.txt)（源码可见，非 OSI 开源）。未列文件沿用原有权利状态。历史版本的授权继续有效。
