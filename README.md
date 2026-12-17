# AI 接力站 · AI Relay Station

**换个 AI，项目不用从头交代。**

把「以哪份文件为准」「之前为什么这么定」「接下来做什么」放到一个小工作区。下一位 AI 拿到一份能照着做的交接，而不是一整串聊天记录。

[打开接力站](https://hauer2002.github.io/ai-relay-station/) · [试用源文件](source/exhibit-captions-approved.md)

**五分钟试一次**：点「试用虚构项目」→ 复制交接 → 粘到另一个 AI，同时附上试用源文件，说「请执行这一步」。看它是否保留两件藏品、不用那份更新但未获确认的草稿，也没有替铜钥匙编一个主人。要离线用，就下载 [index.html](https://raw.githubusercontent.com/hauer2002/ai-relay-station/main/index.html) 用浏览器打开。

---

**Switch assistants without starting over.**

Keep the source of truth, the reasons behind your decisions, and the next action in one small workspace. The next assistant gets a usable handoff, not a chat transcript.

[Open Relay Station](https://hauer2002.github.io/ai-relay-station/) · [Sample source file](source/exhibit-captions-approved.md)

**Try it in five minutes:** Switch to English, load the fictional project, then paste the handoff into another assistant. Attach the sample source and ask it to do the next step. It should keep both objects, ignore the newer unapproved draft, and leave the brass key's owner unknown. For offline use, download [index.html](https://raw.githubusercontent.com/hauer2002/ai-relay-station/main/index.html) and open it in your browser.

---

Markdown 用来交接，JSON 用来下次接着填。工具不会上传文件，也不会替另一个 AI 获取文件权限。搭配 [跨对话续接 Skill](https://github.com/hauer2002/project-handoff-skill) 使用。

Share Markdown; reopen the workspace with JSON. The app uploads nothing and does not grant another assistant file access. Pair it with the [Project Handoff Skill](https://github.com/hauer2002/project-handoff-skill).
