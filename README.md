# Claude Skills 合集

一个收录我自己设计、实际在用的 Claude Skills 的公开仓库。

每个 Skill 都是基于真实需求打磨出来的——不是为了演示而写的玩具，是我自己在学习、内容创作、日常工作流里反复验证过、确实有用才放上来的。

欢迎直接下载使用，也欢迎提 Issue 交流改进想法。

---

## 📦 已收录的 Skills

| Skill | 简介 | 适用场景 |
|---|---|---|
| [icap-learning-coach](./icap-learning-coach) | 基于认知负荷理论（Cognitive Load Theory）和 ICAP 学习框架的学习教练。先用真实材料教你范例学习（worked example），再用诊断题验证是否真正掌握，按真实水平定制后续学习任务。 | 系统学习一门新技能/新概念，尤其适合需要扎实掌握、不只是"听懂"的场景（考证、技术学习等） |

> 更多 Skill 会持续添加，欢迎 Star/Watch 这个仓库获取更新。

---

## 🔧 怎么安装使用

### claude.ai 网页版 / App 用户

1. 进入对应 Skill 的文件夹，下载 `SKILL.md`
2. 打开 claude.ai → 左下角头像 → **Settings**
3. 确认 **Capabilities/Features** 里的 **"Code execution and file creation"** 已开启
4. 进入 **Customize → Skills**，点击 **"+"** 上传文件
5. 确认该 Skill 在列表中处于**开启**状态

> 注意：claude.ai 上传时通常需要打包成 `.skill` 文件（zip格式）。如果你下载的是单独的 `SKILL.md`，需要先放进一个以 Skill 名命名的文件夹里再压缩打包，或者直接在对话里让 Claude 帮你打包。

### Claude Code 用户

```bash
mkdir -p ~/.claude/skills
cp -r icap-learning-coach ~/.claude/skills/
```

重启 Claude Code 会话即可生效。

---

## 🙋 关于我

我是小亮，专注用 AI 提升物流/供应链行业的工作效率，同时在 YouTube 做 AI 学习内容分享。

频道slogan：**中年的我们学习AI，时间刚刚好**

---

## 📄 License

MIT License — 自由使用、修改、分享，欢迎注明出处但不强制。
