# Awesome AI Tools CN

中文整理的热门开源 AI 工具清单，亲测过的才收录，标注用途、门槛与坑。

## Muse 扩展

- [MuseLink](https://github.com/Aenvo/MuseLink) — 让云端 Muse 安全操作自己的 Windows/Linux/macOS：文件读写、沙箱命令、本机 Agent 派单。走官方自定义连接器，不碰账号。坑：默认全盘授权加公网入口，建议缩目录或切 Tailscale Serve 内网。
- [wechat-ilink-muse-bridge](https://github.com/gfydfhcf/wechat-ilink-muse-bridge) — 腾讯官方 iLink 协议把 Muse 接进微信，独立机器人身份。坑：主动推送 context_token 约一天过期。
- [muse-wechat-bot](https://github.com/l2890532051-netizen/muse-wechat-bot) — iLink 微信桥单文件版，事件钩子零空转。

## 免费算力

- [google-colab-cli](https://github.com/googlecolab/google-colab-cli) — 谷歌官方，Colab 免费 T4 显卡挂进终端。需 Google 账号授权。
- AMD AI Developer Program — 免费计划，$100 Developer Cloud 额度约 50 小时 MI300X，AI Academy 免费课程带 GPU 实验。激活后 30 天过期，攒好实验再开。
- Oracle Cloud Always Free — 永久免费 ARM 2 核 12G（旧教程 4 核 24G 已缩水），要信用卡验卡，闲置回收，抢机看库存。

## 浏览器与抓取

- [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) — Chrome 官方 DevTools MCP，性能 trace/网络/控制台深度调试。坑：默认收集使用统计，记得关。
- [muse-xkit](https://github.com/Jonnyhlkw/muse-xkit) — 免登录只读 X，零依赖纯 Python。第三方镜像通道，只读公开内容。

## 内容生产

- [muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) — Muse Video 30 秒一镜到底六段式分镜模板加抽帧质检。
- [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — 设计智能技能，治 AI 塑料感排版。

## 方法

- [muse-active-learning](https://github.com/shuo4476-ship-it/muse-active-learning) — AI 遇到不会的先查现有能力、再搜开源方案、经确认后试用沉淀。

## 收录原则

只收亲测或审查过源码的；标注免费额度真实门槛；不收刷量、搬运、绕过风控类工具。

MIT License
