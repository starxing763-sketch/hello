# 网页作品集

我的第一个 GitHub 仓库，放从零开始做的七个单文件网页作品。全部零依赖，用浏览器打开就能玩。

## 在线试玩

- 作品集主页：<https://starxing763-sketch.github.io/hello/>
- 自我介绍页：<https://starxing763-sketch.github.io/hello/profile.html>
- 跑酷小游戏：<https://starxing763-sketch.github.io/hello/runner_game.html>
- 微信备用分享链接（打开更快，可随时下线）：<https://photo-runner-game-57287.app.workbuddy.host/?sharecode=UAY74XUSYE>

## 作品清单

| 文件 | 作品 | 主要功能 |
|---|---|---|
| `index.html` | 个人介绍主页 | 导航、深色切换、作品展示、头像彩蛋 |
| `movies.html` | 影视推荐网站 | 本地弹幕墙、想看/看过、短评、随机推荐 |
| `game_2048.html` | 2048 | 方向键 / WASD / 触屏、撤销、最高分 |
| `puzzle_game.html` | 两关拼图 | 3×3 / 4×4 / 5×5、点击与拖拽、计时步数、看原图、编号辅助 |
| `todo.html` | 待办清单 | 添加、打勾完成、删除、清空已完成、本地保存 |
| `runner_game.html` | 跑酷大冒险 | 换照片当主角、二段跳、下蹲躲横杆、金币与护盾、选手 ID、最高分、手机触屏按钮 |
| `profile.html` | 可编辑自我介绍页 | 换头像、改名字与简介、自由增删爱好/习惯等分类和条目、展示模式、简介打字机效果、顶部随机语录、一键复制、JSON 导出导入（含页脚寄语）、深色平滑过渡、自动保存 |

## 本地运行

```bash
git clone https://github.com/starxing763-sketch/hello.git
cd hello
```

双击任意 `.html` 文件用 Edge / Chrome 打开即可（VS Code 内置预览不执行 JS，交互功能需在浏览器中查看）。

## 技术说明

- 纯 HTML + CSS + JavaScript 单文件，无框架、无后端
- 图片以 base64 内嵌，单个文件即可独立运行
- 最高分、待办、选手 ID、自我介绍资料等使用 `localStorage` 保存在本机浏览器
- 自我介绍页采用「数据变 → `render()` 重绘 → 自动保存」的写法，支持 JSON 备份迁移

## 学习记录

- 2026-12-28：第一次用 Git 从本地提交
- 通过分支 `feature/practice-pr` 与 Pull Request #1 完成第一次分支合并
- 开启 GitHub Pages，把本地网页变成可分享的在线网址
- 2026-12-29：新增可编辑自我介绍页 `profile.html`，并完成作品集 README 更新
