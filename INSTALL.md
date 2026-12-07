# 安装开拍工作台（写给 AI 看的）

> 用户把一句话发给了你（Claude Code、Codex、Gemini CLI 等在终端里的 AI），请你按这份说明把「开拍工作台」装到用户的电脑上并启动。
> 开拍工作台是一个**只在本机运行的网页服务**：写一段想法，自动做成一条短片。装好后用户在浏览器里用 http://127.0.0.1:8781/ 。

## 规矩

- 用简体中文和用户说话，每做完一大步说一句现在到哪了。
- **要管理员密码的命令（sudo、brew 装 cask 等）先告诉用户要做什么，得到同意再执行。** 能不用 sudo 就不用。
- **不要替用户登录、注册、付费，也不要索要、打印或写进聊天里任何密钥。** 密钥由用户自己在网页「环境」页（`/setup`）里填。
- 不改这个仓库的代码。遇到这份说明解决不了的问题，停下来把报错原文告诉用户。
- 不要跑真正的做片任务（会花用户的钱）。

## 第 1 步：下载

如果当前目录已经是工作台（里面有 `release.json`），跳过这一步。否则下载最新版并解开，会得到一个 `kaipai` 文件夹：

```bash
# macOS / Linux
curl -fL https://github.com/seqi781/kaipai/releases/latest/download/kaipai.tgz | tar xz && cd kaipai
```

```powershell
# Windows（PowerShell）
curl.exe -fL -o kaipai.tgz https://github.com/seqi781/kaipai/releases/latest/download/kaipai.tgz; tar -xzf kaipai.tgz; cd kaipai
```

下载的是已经构建好的程序，不用 git，也不用自己构建。

## 第 2 步：Node.js 22.9 以上

`node -v` 看版本。没有或太旧：

- macOS：`brew install node`（没有 Homebrew 就用 nvm）
- Linux：用 nvm：`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash`，重开终端后 `nvm install 22`
- Windows：`winget install OpenJS.NodeJS.LTS`

## 第 3 步：装依赖

```bash
npm ci --omit=dev --ignore-scripts
```

不用编译，也**不用装** Visual Studio、Xcode、build-essential 这些编译工具：数据库依赖（`better-sqlite3`）包里带了 Windows、macOS、Linux 现成的文件。看到 `node-gyp`、`Visual Studio`、「Desktop development with C++」之类的报错，是漏了 `--ignore-scripts`，删掉 `node_modules` 加上它重跑。

## 第 4 步：补环境

```bash
npm run doctor -- --json
```

输出的 JSON 里：

- `agents.cli`：在本机找到的 AI 命令行（就是像你这样的 agent）。`agents.missing` 是没装的常见 AI 和安装命令。
- `items`：每一项检查。`ok: false` 且 `must: true` 的必须补；`must: false` 的可选。
  - `where: "ai"`：交给你装，`fix` 里有建议的命令（ffmpeg、中文字体、Claude Code、Codex 等）。
  - `where: "env"`：密钥和每一步用谁，第 6 步再带用户选；密钥**不要你填**，让用户在网页「环境」页里填。

常见的补法：

| 缺的 | macOS | Ubuntu / Debian | Windows |
|---|---|---|---|
| ffmpeg（要带 libass、libx264） | `brew install ffmpeg` | `sudo apt install ffmpeg` | `winget install Gyan.FFmpeg` |
| 中文字体 Noto Sans CJK SC | `brew install --cask font-noto-sans-cjk-sc` | `sudo apt install fonts-noto-cjk` | 到 notofonts/noto-cjk 的 Releases 下载安装 |
| Claude Code（默认的导演） | `npm install -g @anthropic-ai/claude-code` | 同左 | 同左（还要 Git for Windows） |
| Codex（默认出首帧图） | `npm install -g @openai/codex` | 同左 | 同左 |
| osxphotos（可选：素材乱舞在「照片」图库里找素材） | `pipx install osxphotos`（没有 pipx 先 `brew install pipx`） | 不支持 | 不支持 |

- 导演和生图**不一定**要 Claude Code 和 Codex，第 6 步会带用户选。本机一个 AI 都没有时，先问用户想装哪个（推荐 Claude Code），不要自己挑一个装。
- 新装的 AI 要用户自己在终端里运行一次并登录（`claude`、`codex`），你提醒就好。
- osxphotos 不装也行：用户以后在素材乱舞里要找图库的素材时，AI 会放一张「允许，帮我装好」卡片，环境页也有同样的按钮，点一下就装好并打开「系统设置」那一页。装了的话，提醒用户到「系统设置 → 隐私与安全性 → 完全磁盘访问权限」打开跑工作台的终端（读图库要这个权限）。

补完再跑 `npm run doctor`，直到只剩 `where: "env"` 的项（密钥、角色）。

## 第 5 步：启动

```bash
npm start
```

服务在前台运行，监听 `127.0.0.1:8781`（端口被占了就 `PORT=8782 npm start`）。要让它在后台一直跑：

- macOS / Linux：`mkdir -p data && nohup npm start > data/server.log 2>&1 &`
- Windows（PowerShell）：`Start-Process -WindowStyle Hidden npm -ArgumentList start`

确认起来了：`curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8781/setup` 返回 `200`。

## 第 6 步：带用户一步步选（导演 → 生图 → 视频 → 配音 → 配乐 → 发布）

服务起来以后，带用户把每一步用什么选好。**一次只问一步**，等用户回答再问下一步。每一步先用一句大白话说这一步是干什么的，再列编号选项，让用户回编号；用户说「你定」「随便」就用标了「推荐」的那个。

先拿到本机检测结果（本机有哪些 AI、哪些能当导演）：

```bash
curl -s http://127.0.0.1:8781/api/v1/setup
```

`probe.agents.cli` 是本机找到的 AI：`args` 不为空的才能当导演；`modelArg` 不为空的能指定模型，`models` 是常用模型名。`current` 是现在的设置。厂商列表在 `src/lib/vendors.ts`。

问法照这个样子（选项按本机实际检测到的列，没装的不列）：

```text
第 1 步 · 导演：把你的想法写成分镜（拆镜头、写画面描述、字幕和台词）
  1. 自动（推荐）：现在会用你电脑上的 Claude Code，以后装了别的也会自动挑
  2. Claude Code，自己选模型：sonnet（默认）/ opus / haiku
  3. Codex
  4. 第三方厂商：DeepSeek、通义千问、豆包、Kimi、Claude、OpenAI、Gemini……（要你自己填密钥）
  5. 自定义接口（任何兼容 OpenAI 格式的）
回编号就行，不确定就回「你定」。
```

每一步的选项：

| 步骤 | 选项（推荐的放第一个） |
|---|---|
| 导演 | 自动（推荐）；本机每个能当导演的 AI（能指定模型的再问一句用哪个模型，不说就用默认）；第三方厂商；自定义接口 |
| 生图 | 本机 Codex（推荐，装了才列；能照着参考图画，人物更一致）；第三方厂商（火山方舟 Seedream、OpenAI、硅基流动）；自定义接口。本机别的 AI 画不了图，不要列 |
| 视频 | 开拍 API（推荐，一个密钥就能用，要用户填 `MUSE_API_KEY`）；第三方厂商（火山方舟 Seedance、阿里百炼·万相、MiniMax 海螺）；自定义接口。视频没有本机选项 |
| 配音 | 阿里百炼（要用户填百炼的 API Key）；不配音（推荐给还没有百炼账号的） |
| 配乐 | 从曲库里挑（`current.music.tracks` 是曲库有几首，0 首就说明要先放歌）；不配乐 |
| 发布 | 成片自动投到开拍网站：要（推荐）/ 不要；署名（可以不填）。再问要不要一键发到自媒体：国内平台 / 海外平台 / 都要 / 不要；要的话做完这一步后按最后的「附：部署自媒体发布」去装 |

全部问完，把选择复述一遍让用户确认，然后**用环境页的同一个接口一次写进去**（它会检查、写进 `.env`、马上生效）：

```bash
curl -s -X POST http://127.0.0.1:8781/api/v1/setup -H 'content-type: application/json' -d '<下面拼好的 JSON>'
```

| 选择 | 写进 JSON 的部分 |
|---|---|
| 导演：自动 | `"director": {"kind": "auto", "localModel": ""}` |
| 导演：本机 Claude Code + 模型 | `"director": {"kind": "claude", "localModel": "opus"}`（不指定就 `""`） |
| 导演：本机别的 AI | `"director": {"kind": "cli", "bin": "codex", "localModel": ""}`（`bin` 用 `agents.cli` 里的 `bin`） |
| 生图：本机 Codex | `"image": {"kind": "codex", "localModel": ""}` |
| 视频：开拍 API | `"video": {"kind": "muse", "model": ""}` |
| 配音：不配音 | `"voice": {"on": false}` |
| 配乐 | `"music": {"on": true}` 或 `{"on": false}` |
| 发布 | `"publish": {"autoSubmit": true, "author": "署名"}` |

**要密钥的选择（第三方厂商、自定义接口、开拍 API 的密钥、百炼配音）不要放进 JSON，也不要在聊天里要密钥**：告诉用户打开环境页对应的那一步，选好、填上密钥、点保存：导演 `http://127.0.0.1:8781/setup#step-director`，生图 `#step-image`，视频 `#step-video`，配音 `#step-voice`。

写完看返回的 `probe.bad`：0 就是都齐了；不是 0 的话，把还缺的项（多半是要用户填的密钥）和对应的环境页链接告诉用户。

联网搜索不用问，默认自动（创作、素材乱舞里 AI 查资料、找图时用）。用户要换，让他去 `/setup#step-search`。想全网搜图的，装好 Docker 后运行 `npm run searxng`，再重启工作台（可选）。

## 第 7 步：交给用户

告诉用户：

1. 你刚才帮他选了什么（一步一行），还有哪几步要他自己去环境页填密钥（给链接）。环境页 http://127.0.0.1:8781/setup 按同样的顺序排着，以后想换随时改，改完点保存马上生效。
2. 「环境」页显示「都齐了」以后，回首页 http://127.0.0.1:8781/ ：在对话框里说一句想做什么，选画面是「AI 生成」（要花钱）还是「用我的素材剪」（不花钱），再点「开始」。做到哪了、哪些在等他处理，都在首页的任务栏里。
3. 以后再启动：在这个目录里 `npm start`。更新：有新版时网页会弹通知，点「更新」就行，`data/`、`.env` 都会留着。
4. 成片做好后会**自动投到开拍网站**（seqi.usehooo.com，管理员审核后公开），不想要可以在「环境」页关掉。
5. 花钱的是用户自己的账号：导演（Claude Code 等）、出图（Codex 等）、视频（muse，每段 10 秒）、配音（百炼）。

## 附：部署自媒体发布（第 6 步「发布」里用户要了才做）

**先问用户**：「要不要顺便部署自媒体发布？装好后成片能一键发到抖音、小红书、快手、视频号、B站（social-auto-upload），以及 TikTok、X、YouTube 等（AiToEarn）。不装也完全不影响做片。」用户说不要就跳过。用户只要其中一部分（比如只要国内平台）就只装那一部分。

这两个都是**别人的独立项目**，规矩：

- 装在工作台目录**外面**（和工作台并列的目录），不要放进工作台仓库，也不要为了它们改工作台的代码。
- 它们装不上、报错，就停下来把报错告诉用户，然后接着往下走：工作台照样能用，只是没有一键发布。
- 扫码登录、授权账号、注册、拿 API Key 都让用户自己做，你只说明在哪做。

### 国内平台：social-auto-upload

照它自己的说明装（https://github.com/dreammis/social-auto-upload 的 `docs/install.md`，要 Python 3.10–3.12 和 `uv`）：

```bash
cd ..                                   # 工作台目录的上一级
git clone https://github.com/dreammis/social-auto-upload.git
cd social-auto-upload
uv venv && uv pip install -e .          # 没有 uv：先装 uv（https://docs.astral.sh/uv/），不要改用 requirements.txt
cp conf.example.py conf.py
PLAYWRIGHT_DOWNLOAD_HOST="https://npmmirror.com/mirrors/playwright" .venv/bin/patchright install chromium
.venv/bin/sau --help                    # 能打出帮助就装好了（Windows 是 .venv\Scripts\sau.exe）
```

然后：

1. 把这个目录的**完整路径**告诉用户，请用户在「环境」页的「自媒体发布」里填进 social-auto-upload 的目录（也可以你写进工作台的 `.env`：`SAU_DIR=<完整路径>`，然后重启工作台）。
2. 告诉用户怎么登录账号（要用户自己扫码）：在 social-auto-upload 目录里运行 `.venv/bin/sau douyin login --account 名字`；平台名：抖音 `douyin`、小红书 `xiaohongshu`、快手 `kuaishou`、视频号 `tencent`、B站 `bilibili`。生成了二维码图片的话，直接把图片给用户看。B站还要在「环境」页填投稿分区号。
3. 以后不用手动更新：工作台每次发布前会自动 `git pull` 到最新，依赖变了会自动重装。

### 海外平台：AiToEarn

两种方式，问用户选哪种：

- **用官方服务（简单）**：用户在 https://aitoearn.cn （海外用 https://aitoearn.ai ）注册，在里面授权 TikTok、X 等账号，在「设置 → API Key」建一个 Key；然后在工作台「环境」页填 AiToEarn 地址（`https://aitoearn.cn`）和 API Key。
- **自己部署（数据在自己手里，要 Docker）**：

  ```bash
  cd ..
  git clone https://github.com/yikart/AiToEarn.git
  cd AiToEarn
  # 按仓库里 DOCKER_DEPLOYMENT_CN.md 配好必填的认证密钥（JWT_SECRET 等）
  docker compose up -d                  # 打开 http://localhost:8080
  ```

  按它的文档配置 Relay（用官方凭据完成抖音、TikTok 等平台的授权）。然后请用户在 http://localhost:8080 里注册、授权账号、建 API Key，在工作台「环境」页填地址 `http://localhost:8080` 和 API Key。
