# OpenList Claude 风美化

最近拿 AI 改了一下自己的 OpenList 界面，本来只想换个颜色，结果首页、播放器、歌词、公告、加载动画基本全拿 AI 重做了一遍。

整体走 **Claude 风**：暖纸底 + 陶土橙 `#d97757`，衬线标题 + 无衬线正文。

> 原帖：[linux.do/t/topic/3344047](https://linux.do/t/topic/3344047) · 博客文章：[Openlist美化教程](https://rin.hetw24.dpdns.org/blog/openlist/)

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `header.html` | 自定义头部，填到 OpenList 的「自定义头部」 |
| `content.html` | 自定义内容，填到 OpenList 的「自定义内容」 |

## 使用方法

1. 打开 OpenList 后台 → 设置 → 全局
2. 把 `header.html` 的内容粘贴到「自定义头部」
3. 把 `content.html` 的内容粘贴到「自定义内容」
4. 保存并刷新页面

## 使用前要改的地方

| 要改什么 | 在哪个文件 | 怎么改 |
| --- | --- | --- |
| 名字 | `content.html` 的 `syncHeroVisibility()` | 把 `He-TW` 换成你的名字 |
| 文案 | `content.html` 的 `syncHeroVisibility()` | 个人云盘空间、副标题改成你自己的 |
| 文件夹 | `content.html` 的 `syncHeroVisibility()` | 把 `/CMCC-音乐盘`、`/CMCC-文件盘` 换成你自己的目录 |
| 公告标题 | `content.html` 的 `NOTICE_TITLE` | 默认 `站长公告`，要和你公告里的标题文字完全一致 |
| 加载文案 | `header.html` | `正在载入空间...` 改成你自己的 |

## 说明

- 代码比较臃肿（已经超过论坛限制），但日常使用自测还是非常流畅的。
- 歌词字体因为网络缓存还有一点问题，作者马上期末暂时没时间优化了，欢迎大佬优化指正。

## 出处与致谢

- 「音乐加强」部分的灵感和基础脚本来自某个博客，时间久了想不起作者了，不是原创。原作者看到的话欢迎认领，我会补上署名和原文链接。
- OpenList 项目：[OpenListTeam/OpenList](https://github.com/OpenListTeam/OpenList)
- 部署参考：[agniya32/AgentScope](https://github.com/agniya32/AgentScope/)
