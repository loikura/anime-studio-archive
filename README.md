# StudioArchive · 番剧制作站归档

制作站已合并至 [AnimeKit](https://github.com/loikura/AnimeKit)。维护中的[制作工具说明](https://github.com/loikura/AnimeKit/blob/main/docs/studio.md)包含装配步骤。查阅旧版本时可从 [工作区模型](public/studio-model.js)、[Canvas 导出](public/studio-export.js) 和 [服务端接口](server/studio.mjs) 进入。

三种制作工具共用工作区模型和图片导出流程。从夯到拉支持拖放海报，追番档案计算类型、已看集数和估计时长，喜好表支持按格子填写内容。

## 使用

在 Node.js 24 或以上环境使用。把 `public/` 和 `server/` 合到图文站核心，执行 `drizzle/0006_studio.sql` 或让核心启动器自动迁移。番剧搜索复用评分模块的 Bangumi 客户端。

`studio-model.js` 的 `watchStats(records)` 和 `watchComment(records)` 可独立导入。`studio-export.js` 的 `exportStudio(workspace, mode)` 使用浏览器 Canvas。公开示例预设使用通用栏目文字。可按 `studio-cast.js` 的结构增加你自己的版式、可用头像或评语。

## 许可

原创代码采用 [MIT](LICENSE)，允许使用、修改和再分发。第三方依赖及另行下载的素材按各自许可使用。
