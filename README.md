# 欢乐伙伴 词语练习

新加坡《欢乐伙伴》华文词语练习的离线网页版（PWA）：连一连、填一填（错字改在田字格里）、句子选一选、读一读（可录音、名家散文节选）、词语听写（田字格「跟写 / 自由写」）。覆盖 2上–6下共 77 课。

正式站点：https://seekyan.github.io/hlhb/
首次加载后支持离线打开与录音；录音、进度只存在各自设备上，不上传。

## 文件（站点运行最小集）

- `index.html` 整个应用（题库、语音、笔顺、录音、报告全在里面）
- `sw.js` 离线缓存
- `manifest.webmanifest` + `icon-180.png` / `icon-512.png` 主屏幕安装信息（图标：卡通小朋友 + 田字格「词」+ 小喇叭）
- `robots.txt` 禁止搜索引擎收录（`User-agent: *` / `Disallow: /`）
- `CHANGELOG.md` 版本记录；`README.md` 本文件；`.gitignore` 忽略大文件与备份

## 站点纪律

- 每次更新：替换 `index.html`，同时把 `sw.js` 第一行 `CACHE` 版本号递增（当前 `hw2-v2026-12-30c`），提交后自动部署。
- 页面 `<head>` 固定带三条 noindex（robots / googlebot / bingbot），`robots.txt` 保持 `Disallow: /`：凭链接可打开，搜索引擎搜不到。
- 发布后 `curl` 三查：`sw.js` 第二行是新版本、`index.html` 含 `name="robots" content="noindex`、`robots.txt` 返回 `Disallow: /`。
- 不要提交：学习记录与备份 JSON、家长密码、教材原页与答案册、截图、docx、ZIP。

## 相关文档（不进仓库）

完整源码、`Requirements.docx`、`Handoff.docx`、`PDF教材转互动课程指南.docx`、历史版本 ZIP 均在本地 NAS `Z:\00.Learning_Hub\02.App_Library\Apps\欢乐伙伴词语听写\`。
