# 桌角知识卡 · Daily Knowledge

把任务分给几个 AI Agent 之后，常常要等几分钟。去做别的事，可能刚开始就收到回复。可一旦忙进去，又容易忘了回来看。

桌角知识卡就放在 Mac 桌面一角。等回复时点开一张，花 30–60 秒读懂一个概念。哪个 Agent 先回，就收起卡片接着聊。

**[下载 Mac 版（.dmg）](https://github.com/greyxiong/daily_knowledge/releases/latest/download/Daily-Knowledge.dmg)**　·　[先在网页上试读一张](https://daily-knowledge-steel.vercel.app/book/#try)

[![四款主题都可以切换。图中展示书页猫、蓝晒档案、口袋刊物和工业掌机各自收起和展开的样子。](book/media/four-theme-poster.webp)](https://daily-knowledge-steel.vercel.app/book/)

## 一张卡能读到什么？

比如，你正在犹豫要不要再花一周做调研。「信息价值」这张卡给了一个判断方法：先问自己，**听到什么答案，我会改变选择？** 如果每种答案都指向同一个决定，这次调研对这个决定的价值就是零。

每张卡先说清概念的意思，再给出直觉解释和一个具体的例子。想接着读，点「读全文」，也可以按领域探索系统思维、决策科学等主题。[按领域浏览知识库](https://daily-knowledge-steel.vercel.app/topics/)

## 怎么安装？

适用于 macOS 13 及以上，支持 Apple 芯片和 Intel Mac。

1. 下载并双击打开 `Daily-Knowledge.dmg`。
2. 把 **Daily Knowledge** 图标拖进同一窗口里的 **Applications（应用程序）** 文件夹。
3. 复制完成后，在访达的「应用程序」里双击 **Daily Knowledge**。

<details>
<summary>开发与维护</summary>

这个仓库存放产品页和网页版知识库。课程原文在 [content/lessons](content/lessons)，课程索引在 [data/lesson-index.json](data/lesson-index.json)。

本地运行网站需要 Node.js 22 或以上版本和 Python 3。在仓库目录执行以下命令。

```bash
npm ci
npm test
npm run build
npm run dev
```

打开 [本地产品页](http://localhost:5173/book/) 或 [本地知识库](http://localhost:5173/topics/)。构建产物在 `public/`，Vercel 使用仓库中的 [部署配置](vercel.json)。

[课程生成与发布](docs/automation.md) · [订阅任务规范](automation/subscription-course-prompt.md) · [历史课程迁移记录](docs/migration.md)

</details>
