# 中国通史本体论 · Chrono-Sino Ontology

以**时空舆图**为入口的中国通史本体论站点：上起上古、下至民国，二十四史全文与白话各自成册，断代史书另设本体论子站；本站只做门厅与聚合，不复制子站正文与语料。

- 线上地址：https://yejinlei.github.io/tongshi-ontology/
- 门厅：`index.html`　时空舆图：`map.html`　文献目录：`sites.html`

## 三个页面

| 页面 | 内容 |
| --- | --- |
| `index.html` 门厅 | 22 段通史分期（其中 17 期有疆域快照）、24 部正史条、断代子站目录 |
| `map.html` 时空舆图 | 上起战国、下至民国的交互式历史地图：历代政权疆域与政区快照、古今地名沿革、名关与人物行迹，可与现代省界对照 |
| `sites.html` 文献目录 | 24 部正史逐部列出原文与白话入口，按正史序排列，可搜索 |

## 数据与页面分离

页面只负责渲染，数据以 JSON 独立存放，新增史料或子站不必改页面：

- `data/timeline.json` —— 通史分期（22 段，含起讫年、是否带疆域快照）
- `data/sites.json` —— 子站注册表与二十四史书目（含原文／白话目录名、卷数、提要）

## 目录

```
index.html  sites.html  map.html
css/style.css        时空舆图引擎样式（照搬，见下）
css/tongshi.css      本站外壳样式
js/*.js              时空舆图引擎脚本（照搬，见下）
js/tongshi.js        本站页面渲染
assets/terrain/**    地形晕渲瓦片（照搬）
assets/audio/**      背景音乐（照搬）
data/*.json          本站数据
```

## 来源与授权

**时空舆图部分**（`map.html`、`css/style.css`、`js/*.js`、`assets/terrain/**`、`assets/audio/**`、图标等）照搬自开源项目 **江山时序 · Chronicles of the Realm**（`DeanChensj/jiangshan-map`，作者 Dean Chen，**GPL-3.0**），仅改写品牌名、标题与站内外链，并移除其防搬运防护脚本；该部分整体以 **GPL-3.0** 授权再发布，完整源码与许可证见上游仓库。

**本站自建部分**（`index.html`、`sites.html`、`css/tongshi.css`、`js/tongshi.js`、`data/*.json`）为原创内容。

疆域为示意性近似，非精确测绘边界，不得作界址依据；地形晕渲据 SRTM 与 GMTED2010 公开高程数据。详见 [ATTRIBUTION.md](ATTRIBUTION.md) 与 [LICENSE](LICENSE)。

## 子站

- 《史记》深度本体论 —— https://yejinlei.github.io/shiji-ontology/
- 华夏时空 · ChronoSino —— https://yejinlei.github.io/agent-history/
- 中国历史本体论工程 —— https://yejinlei.github.io/history/

## 本地运行

纯静态站点，无需构建：

```bash
python3 -m http.server 8803
# 打开 http://127.0.0.1:8803/index.html
```
