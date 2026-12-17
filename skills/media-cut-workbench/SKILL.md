---
name: media-cut-workbench
description: >-
  自媒体视频工作台（media-cut-workbench，命令 workbench）的安装、初始化、升级和使用入口。
  用户想搭一个做短视频 / 自媒体视频的工作台，或者说「装工作台」「初始化工作台」「升级工作台」「接入动效库 / 音效库」，
  或者当前目录里有 workbench/ 数据文件夹、用户要建账号、做一期视频、找动效 / 音效 / 配乐时使用。
  Use when the user wants to set up, upgrade or use the local media workbench for short-video production.
license: Apache-2.0
compatibility: 需要 Node.js 22 或更新和 npm；命令行 media-cut-workbench 不低于 metadata.version
metadata:
  version: "0.2.1"
---

# 工作台（media-cut-workbench）

一个本地的自媒体视频工作台：账号、记忆、任务、动效库、音效库、配乐库都是用户电脑上的文件，网页只用来看。工作台不调用任何模型，干活的是你（用户的 agent）。

这份 Skill 只管**装好、初始化、升级**。装好以后，日常怎么用写在工作目录的 `AGENTS.md` 里（工作台自动维护），细节用 `workbench guide` 查。

## 每次先做这一步

在用户的工作目录（通常就是当前会话目录）运行：

```bash
workbench status --json
```

- 命令不存在 → 看下面「装命令行」。
- 输出里的 `version` 比这份 Skill 开头的 `metadata.version` 旧 → 先告诉用户，同意后 `workbench update`，否则下面有些命令可能还没有。
- 输出里的 `next` 是下一步要做的事：`ask` 是要先问用户的话，用户同意了再运行 `commands` 里的命令。做完一步再跑一次 `status --json`，直到 `next` 为空或者只剩用户不想做的建议步骤。
- `initialized` 为 true 且没有必须的步骤 → 直接读工作目录的 `AGENTS.md`，按里面做。

## 装命令行

1. `node -v`：需要 Node.js 22 或更新。没有或太旧时告诉用户去 https://nodejs.org 装 LTS 版（用 nvm 的可以 `nvm install 22`）。不要擅自改用户的默认 Node 版本。
2. `npm install -g media-cut-workbench`
   - 权限报错（EACCES）时不要用 sudo，改用 `npx -y media-cut-workbench@0 <命令>` 代替下文所有的 `workbench <命令>`（免安装，也不受 nvm 切换 Node 版本影响）。
   - 下载失败或很慢：`npm config get registry` 看用的是哪个源；国内网络可以加 `--registry=https://registry.npmmirror.com`。
   - 你在沙箱里（比如不能联网、不能写全局目录）时，不要反复重试：向用户申请权限再运行，或者把命令原样给用户，请用户在自己的终端里运行。
   - 用户给了离线包（`media-cut-workbench-kit-*.zip`）时，见下面「离线包」。
3. `workbench --version` 确认装好。
4. 你是从网页或仓库里读到这份说明、还没把它装成 Skill 的话，运行 `workbench setup`：把这份 Skill 装进本机的 Claude Code / Codex（用户级目录），以后在任何目录都能用，升级工作台时会自动更新。通过插件市场装的不用做这步。

## 初始化（status 的 next 是 init 时）

- 工作目录要是一个专门的文件夹，比如「~/Videos/我的工作台」。**不能是用户主目录或磁盘根目录**；当前会话开在这些地方时，请用户新建一个文件夹并在那里重新打开 agent，或者问清楚路径后加 `--workspace <路径>`。
- 先告诉用户会发生什么，同意后运行：
  ```bash
  workbench init
  workbench open --background
  ```
  `init` 会建 `workbench/` 数据文件夹，在 `AGENTS.md`、`CLAUDE.md` 里加一段说明（区块外用户自己写的内容不动）。`open` 会在后台启动网页，把输出里的地址给用户。
- 然后读一遍 `AGENTS.md` 和 `workbench/README.md`。

## 接下来引导用户（按 status 的顺序，一次问一件事）

1. **建账号**：问清楚叫什么、在哪个平台、讲什么、给谁看，然后
   `workbench account create <英文ID> --name <名称> --platform <平台>`，把聊到的定位写进账号的 `profile.md`。
2. **扩展库**：`workbench library recommend`，把推荐的库（名字、一句话说明、协议）念给用户，用户选了再 `workbench library install <代号>`，可以一次装多个。
3. **HyperFrames 官方 Skill**（用 HTML 做视频、渲染成片时用）：用户同意后 `npx hyperframes skills update`。
4. **配乐**：问用户有没有自己有版权、买过授权或者平台曲库里能用的音乐；有就在网页「配乐」页上传，或者 `workbench bgm add <文件> --rights <own|licensed|platform|free>`。
5. `workbench doctor --json`：渲染成片要 FFmpeg 和 Chrome，按输出里的修复命令提示用户。

每一步用户都可以说「先不用」，跳过就行，以后 `status` 还会提醒。

## 升级

- `status` 提示有新版本，或者用户说「升级工作台」时：先 `workbench update --check` 告诉用户会更新什么，同意后 `workbench update`。
- `update` 会：升级命令行、刷新装进 agent 的这份 Skill、更新从 npm / git 装的扩展库、重新生成 `AGENTS.md` 里的说明、重启旧版本的网页服务。**不会动** `workbench/` 里的账号、记忆、任务、个人动效、个人音效和配乐。
- 数据格式有变化时工作台会自动迁移，迁移前把数据备份到 `workbench/.cache/backups/`。

## 离线包

离线包（`media-cut-workbench-kit-<版本>.zip`）给不方便联网的人用，里面有命令行安装包、扩展库、第三方 Skill 和预览缓存。**它不是工作目录，不要解压到工作目录里。**

```bash
npm install -g <解压后的离线包>/media-cut-workbench-<版本>.tgz   # 装命令行；有 kit.json 的那一层
workbench init                                             # 在工作目录里
workbench update --from <离线包 zip 或解压后的文件夹>        # 接入扩展库、Skill、预览缓存
```

以后拿到新的离线包，同样运行 `workbench update --from <新离线包>`。

## 规矩

- 文件是唯一的真相：账号、记忆、任务都直接读写 `workbench/` 里的文件；`AGENTS.md` 里「本区块由工作台自动维护」的那段不要手改，改了会被覆盖。
- 所有命令都支持 `--json`；出错时 `ok` 为 false，`error.hint` 是修复方法。
- 动效、音效、配乐的编号（`X-HF-012`、`S-SFX-003`、`B001`）用户会直接报给你，用 `workbench motion show` / `sound show` / `bgm show` 查。
- 不确定的时候：`workbench guide` 列出说明文档，`workbench --help` 看全部命令。
