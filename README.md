# 工作台（media-cut-workbench）入口 Skill

人和 agent 一起做自媒体短视频的本地工作台。账号、记忆、任务、动效库、音效库、配乐库都是你电脑上的文件，网页用来看；干活的是你自己的 agent（Claude Code、Codex 等）。

> **如果你是 agent**：读 [`skills/media-cut-workbench/SKILL.md`](skills/media-cut-workbench/SKILL.md)，按里面的步骤帮用户安装和初始化。

## 最简单的用法

1. 新建一个文件夹，比如「我的工作台」，在这个文件夹里打开 Claude Code 或 Codex。
2. 对 agent 说：

   > 按 https://github.com/whoami1688/media-cut-workbench 帮我装好工作台。

agent 会装好命令行（npm 包 `media-cut-workbench`），把这个 Skill 装进 agent，在当前文件夹初始化，然后一步步问你：建什么账号、要不要装动效库和音效库。

## 作为插件安装

**Claude Code**

```bash
claude plugin marketplace add whoami1688/media-cut-workbench
claude plugin install media-cut-workbench@media-cut-workbench
```

**Codex**

```bash
codex plugin marketplace add whoami1688/media-cut-workbench
codex plugin add media-cut-workbench@media-cut-workbench
```

**其他 agent**：把 `skills/media-cut-workbench/` 复制到 agent 的 skills 目录（比如 `~/.agents/skills/`），或者 `npx skills add whoami1688/media-cut-workbench`。

装好后在任意文件夹里对 agent 说「帮我在这里搭一个做短视频的工作台」。

## 已经装过命令行

```bash
workbench setup      # 把这个 Skill 装进本机的 Claude Code、Codex
workbench status     # 现在走到哪一步、下一步做什么
workbench update     # 升级
```

## 离线包

不方便联网时，可以向分享给你的人要离线包 `media-cut-workbench-kit-<版本>.zip`，里面的「安装说明.md」写了步骤。

## 许可

Apache-2.0
