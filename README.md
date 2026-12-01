# OS 冠军支持列表 · Champion Support

按位置（上单 / 中单 / 打野 / 下路 / 辅助）整理的英雄支持清单静态页，纯 HTML + CSS + 原生 JS，无构建、无依赖。

## 目录结构

```
index.html     页面结构、样式与交互（单文件）
data.js        英雄数据，改这里就能增删英雄
```

## 怎么改内容

英雄数据集中在 `data.js`，每个英雄一行：

```js
{ name: "蒙多医生", tags: ["官方"] }
```

- `name` 必须是腾讯官方英雄名（如「阿狸」「德莱厄斯」），脚本会用它去匹配称号、英文名、定位和拼音关键词。
- `tags` 为支持来源标签，页面已内置配色：`官方` `MIKU` `X` `常规` `RE` `SP`。
- 位置区块的 `wip` 字段控制「WIP N 位在研」徽标显示的数量。

如果新增了 `data.js` 里没有的英雄，需要同步补 `title` / `alias` / `role` / `kw` 四个字段（`alias` 是英文名，用于拼图标地址）。

## 图标来源

- 主：`https://game.gtimg.cn/images/lol/act/img/champion/{alias}.png`（腾讯官方，国内访问快）
- 兜底：`https://ddragon.leagueoflegends.com/cdn/.../champion/{alias}.png`（加载失败自动切换）

## 本地预览

直接双击 `index.html` 即可，无需起服务。

## 部署

仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`，站点地址为：

```
https://x8712305.github.io/outis-support/
```

页面内所有资源均使用相对路径或绝对 URL，放在子路径下也能正常显示。

---

英雄图标与名称版权归 Riot Games / 腾讯所有，本页仅作支持情况整理展示。
