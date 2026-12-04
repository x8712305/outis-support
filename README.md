# OS 英雄支持列表 · Hero Support

按位置（上单 / 中单 / 打野 / 下路 / 辅助）整理的英雄支持清单静态页，纯 HTML + CSS + 原生 JS，无构建、无依赖。

## 目录结构

```
index.html     页面结构、样式与交互（单文件）
data.js        英雄数据，改这里就能增删英雄
files/         页面右上角「文件下载」提供的插件文件
```

## 怎么改内容

英雄数据集中在 `data.js`，每个英雄一项：

```js
{ name: "蒙多医生", tags: ["官方"] }
```

- `name` 必须是腾讯官方英雄名（如「阿狸」「德莱厄斯」），脚本会用它去匹配称号、英文名、定位和拼音关键词。
- `tags` 为合集标签，页面已内置配色：`官方` `MIKU` `X` `RE` `SP` `ARDENT` `PT`。
- 新增 `data.js` 里没有的英雄时，需要同步补 `title` / `alias` / `role` / `kw` 四个字段（`alias` 是英文名，用于拼图标地址）。

## 文件下载

`index.html` 里的 `FILES` 数组决定浮窗中列出哪些文件：

```js
{ name: "RE.os", path: "files/RE.os", size: "462 KB", date: "2026-12-01 06:09" }
```

把文件放进 `files/` 目录，再往 `FILES` 里加一行即可。

## 评论与合集点赞

英雄详情弹层里可以针对「某个英雄 + 某个支持来源」独立评论，也能给该合集点赞。

- 数据路径：`/c/{alias}/{tag}`，例如 `/c/Jayce/MIKU`，评论和点赞都挂在这个路径上
- 服务端：Waline（`https://outis-comment.vercel.app`），数据存在 Neon PostgreSQL
- 点赞计数用 Waline 的 `article` 计数器（`reaction0`），一次批量拉全站，汇总后显示在筛选栏
- 昵称默认按访问者省份生成（`山西网友#417` 这种），拿不到地区就随机生成；输入框里可以随时改
- 头像默认隐藏：不带邮箱时所有人都是同一张默认图，没有区分意义

管理后台：`https://outis-comment.vercel.app/ui`（管理员账号 `541412316@qq.com`）。

## 图标来源

- 主：`https://game.gtimg.cn/images/lol/act/img/champion/{alias}.png`（腾讯官方，国内访问快）
- 兜底：`https://ddragon.leagueoflegends.com/cdn/.../champion/{alias}.png`（加载失败自动切换）

## 本地预览

直接双击 `index.html` 即可；文件下载按钮需要 http 协议，本地测试用 `python -m http.server` 打开。

## 部署

仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`，站点地址为：

```
https://x8712305.github.io/outis-support/
```

页面内所有资源均使用相对路径或绝对 URL，放在子路径下也能正常显示。

---

本页面由 QQ541412316 更新，提供建议请联系我，后续更新合集评分系统。
