[![AI 协会周报协作系统 · AI Newsletter Editorial Workflow](ross-guide/cover.svg)](https://wym671222-cyber.github.io/ai-weekly/)

# AI 协会周报协作系统 · AI Newsletter Editorial Workflow

**[在线体验 ↗](https://wym671222-cyber.github.io/ai-weekly/)**　·　[使用示例](#使用示例)　·　[Agent 指南](AGENTS.md)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)

十条候选消息里，哪些值得放进本周简报，第一条该写什么？编辑可以在同一个浏览器里切换演示角色，试一遍从收集选题到调整顺序、生成带链接的转发文案的全过程。

[![AI 协会周报协作系统界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/ai-weekly/)

左侧显示八个编辑步骤。初次打开停在第 4 步，右上角可以切换角色。用预置选题即可继续，不必填写新闻或配置模型。

## 适合做什么

| 如果你想 | 可以这样用 |
| --- | --- |
| 汇总候选 | 体验成员补充标题、HTTPS 链接和推荐说明，再由管理员结束收集。 |
| 复核与排序 | 查看示例评分和不同角色的建议，手动删留选题，用箭头或拖动调整顺序。 |
| 生成转发稿 | 按最终顺序生成编号、标题和链接，支持复制文案与本地归档。 |

## 使用示例

1. 以「演示管理员」打开初始样本，在第 4 步直接点「结束补充并开始评分」。
2. 在第 5 步对第一条选题点「移出待选」，观察待选数从 8 变成 7。再点「恢复进入待选」，确认数字回到 8。
3. 点「确认待选并开始方案收集」，再点「关闭方案收集」。将第一条「会议纪要」下移一位。
4. 点「确认排序并预览」。检查「表格分析」现在排在第一位，标题下面跟着对应链接，再按需复制文案。

![AI 协会周报协作系统操作示例](ross-guide/detail.png)

第 5 步将门槛、七维综合分和最终待选状态分列展示。默认 10 条候选中有 8 条进入待选，编辑仍可手动调整。

## 使用范围

公开版使用虚构选题、模拟角色和预置分数，数据只保存在当前浏览器。页面不会抓取或核验新闻，不调用模型，也不会向其他成员发送消息。不要把示例标题当作真实新闻引用。

## 本地预览

下载本仓库并在仓库根目录执行以下命令，用浏览器打开 [本地预览](http://127.0.0.1:8080/ai-weekly/)。

```sh
site=$(mktemp -d)
ln -s "$PWD/." "$site/ai-weekly"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

用全新的浏览器上下文打开 index.html，按按钮文字定位第 4 至第 7 步。用「当前待选」验证移出和恢复，用文案预览的首条标题及链接验证排序。把分数标为预置样例，不据此推断真实新闻质量。

- [index.html](./index.html)　应用入口，通过相对路径加载周报交互脚本和样式
- [assets/index-C5L6ev-5.js](./assets/index-C5L6ev-5.js)　浏览器构建产物，包含示例选题、角色切换、评分展示与本地归档逻辑

可检索的任务包括 「AI 新闻周报 多人选题 评分 排序 演示」、「周报编辑 人工筛选 标题链接转发文案」。

AI newsletter editorial review workflow · weekly digest curation drag and drop ranking demo

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

AI战略小咨询（Ross Wang）制作的周报编辑交互演示。
