# [![AI 协会周报协作系统 · AI Newsletter Editorial Workflow · 试着编一期周报](ross-guide/cover.svg)](https://aiross.wang/apps/ai-weekly/)

**[试着编一期周报 ↗](https://aiross.wang/apps/ai-weekly/)** · [个人主页](https://aiross.wang/projects/ai-weekly) · [GitHub 版](https://wym671222-cyber.github.io/ai-weekly/)

周报里，「会议纪要」拿了 90 分，「表格分析」得了 87 分。如果同事明早就要核对一批表格，你会把哪条放在最前面？来当一次值班编辑，从 10 条虚构选题里挑稿、排顺序，再看读者拿到的第一条链接。

[![AI 协会周报协作系统界面全览](ross-guide/overview.png)](https://aiross.wang/apps/ai-weekly/)

左侧蓝色的第 4 步是初次打开时的起点。两名示例编辑都已确认「无补充」，保留右上角的「演示管理员」身份，就能直接开始选稿。

## 让 87 分的「表格分析」上头条

1. 第 4 步留空新闻表单，点「结束补充并开始评分」。
2. 第 5 步把第一条「会议纪要」移出待选，看到 8 条变成 7 条后，再点「恢复进入待选」。这一次，两条都保留。
3. 点「确认待选并开始方案收集」，再点「关闭方案收集」。找到「会议纪要」，用下移箭头把它移到第二位。
4. 点「确认排序并预览」。检查「表格分析」是否排在第 1 条，下面的链接是否指向 pandas 文档。

[![AI 协会周报协作系统 · 让 87 分的「表格分析」上头条](ross-guide/detail.png)](https://aiross.wang/apps/ai-weekly/)

看最右边的两列。两条稿件分别拿到 90 分和 87 分，都进入了待选池。点「移出待选」就能改变结果。上方的目标数量是 6 条，这一轮仍有 8 条可供取舍。

> **选稿和排序可以问两个问题。** 哪些内容值得留下？如果读者只点开第一条，哪一条最能帮他解决眼前的事？

## 还能怎样用

| 想解决的问题 | 可以从这里开始 |
| --- | --- |
| 体验投稿 | 切换到示例编辑，填入虚构标题、公开 HTTPS 链接和一句推荐理由。 |
| 给候选稿把关 | 分开看门槛、七维综合分和最终待选状态，比较成员建议，再决定保留哪些条目。 |
| 整理一版可转发的稿子 | 用箭头或拖动调序，在预览里核对编号、标题和链接，再复制文案或下载归档文件。 |

### 我补充的链接得了高分，系统已经读过原文了吗？

没有。访客补充的选题使用固定示例分数，页面只保存输入。真实周报仍需编辑打开原文，核对来源和发布时间。

## 使用范围

公开版使用虚构选题、模拟角色和预置分数，数据只保存在当前浏览器。页面不会抓取或核验新闻，不调用模型，也不会向其他成员发送消息。不要把示例标题当作真实新闻引用。

## 本地预览

在 macOS 或 Linux 上准备 Git 和 Python 3，复制下面整段命令，即可预览仓库里的静态页面。启动后打开 [本地预览](http://127.0.0.1:8080/ai-weekly/)，按 `Ctrl+C` 停止。

```sh
git clone --depth 1 https://github.com/wym671222-cyber/ai-weekly.git
cd ai-weekly
site=$(mktemp -d)
ln -s "$PWD/." "$site/ai-weekly"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

用全新的浏览器上下文打开 index.html，按按钮文字定位第 4 至第 7 步。用「当前待选」验证移出和恢复，用文案预览的首条标题及链接验证排序。把分数标为预置样例，不据此推断真实新闻质量。

- [index.html](./index.html)　应用入口，通过相对路径加载周报交互脚本和样式
- [assets/index-C5L6ev-5.js](./assets/index-C5L6ev-5.js)　浏览器构建产物，包含示例选题、角色切换、评分展示与本地归档逻辑

可检索的任务包括「AI 新闻周报 多人选题 评分 排序 演示」、「周报编辑 人工筛选 标题链接转发文案」。

AI newsletter editorial review workflow · weekly digest curation drag and drop ranking demo

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

AI战略小咨询（Ross Wang）制作的周报编辑交互演示。

**[打开「AI 协会周报协作系统」↗](https://aiross.wang/apps/ai-weekly/)**　·　[个人主页](https://aiross.wang/projects/ai-weekly)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)
