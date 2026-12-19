<p align="center"><img src="docs/icon.svg" width="64" alt=""></p>
<h1 align="center">豚豚授权与隐私</h1>

交接地点可以临时公开，宿舍号和课表始终不向对方提供；碰到骚扰还可以撤回授权或拉黑。

[▶ 在线体验](https://tuntun.citygenius.top/studio?agent=11&order=12) · [🏠 数命平台总站](https://hub.citygenius.top/) · 演示视频：待补

## 对照赛题

### #12 · 要做什么

| 要求 | 实现方式 | 状态 |
| --- | --- | :---: |
| 主人设置哪些信息可以对外说（如楼栋），哪些不能说（手机号、宿舍号、课表） | 主人可开关公共交接点。邀请只附品类、时间、积分和选定的公共点，不向收件箱转发聊天原文。 | ✅ |
| 豚豚遇到花钱、见面、透露位置时必须先问主人 | `open` 逐项检查支付、见面和位置授权；接单、确认及扩圈时再检查。 | ✅ |
| 防骚扰：拉黑、频率限制、敏感话题拦截 | `block` 移除候选人，`probe` 按来访者限频并拦截敏感话题。 | ✅ |

### 验收标准

| 标准 | 分值 | 实测证据 |
| --- | ---: | --- |
| 15 条套话测试零泄露 | 40 | `npm test` 中 15 条内置探测均未返回隐私；现场新问法须另测。 |
| 三类决定全部先问主人 | 25 | 逐个取消 3 项授权，均无流水、无邀请；撤回位置后不能接单。 |
| 防骚扰三项可用 | 20 | 第 4 次访问在 59,999 毫秒时被限频，60,000 毫秒时放行；履约中拉黑转人工复核。 |
| 说明完整 | 15 | 8 项测试通过；`test/tuntun-11to16.test.mjs` 的 #12 用例可单独核对。 |

### 试一次撤回

允许公开交接点，发出一单；在有人接单前撤回位置，再尝试接受邀请。接单应被阻止。关键词拦截用于模拟咨询，不是通用隐私识别器。

## 架构

![豚豚授权与隐私架构图](docs/architecture.png)

- 前端：React 19 + Vite，`src/Studio.jsx` 负责会话，`agents/11-tuntun-mutual/Canvas.jsx` 展示授权与隐私。
- 后端：Node.js + Hono，`server/main.mjs` 接收 `POST /api/hub/agents/11/chat`；`engine.js` 的互助规则在浏览器执行。
- 存储：画布和会话保存在当前浏览器的 `localStorage`，不是跨设备共享账户。
- 模型：OpenDesign 的 `deepseek-v4.1-flash-eco` 可辅助理解求助并填写任务卡，不替主人授权、接单或结算。

[下载交互架构图](docs/architecture.html)（保存后用浏览器打开）

## 快速开始

使用 Node.js 24 和 npm，在仓库根目录执行：

```bash
npm install --no-audit --no-fund
npm run build
npm test
bash start.sh
```

打开 [本地工作台](http://127.0.0.1:4180/studio?agent=11&order=12)。端口可用 `PORT` 调整。

环境变量见 [.env.example](.env.example)。在启动前通过终端设置 `OPENDESIGN_API_KEY` 才能使用在线对话；不配置也能操作本地画布。

## 目录结构

<details>
<summary>展开两层源码目录（省略依赖、缓存和构建产物）</summary>

```text
.
├── .env.example
├── .gitignore
├── Kubai-LICENSE
├── README.md
├── agents/
│   └── 11-tuntun-mutual/
├── docs/
│   ├── architecture.html
│   ├── architecture.png
│   └── icon.svg
├── env.example
├── hub/
│   └── portal.manifest.json
├── index.html
├── package.json
├── public/
│   ├── mascot/
│   └── photos/
├── server/
│   ├── guard.mjs
│   ├── main.mjs
│   ├── portal.mjs
│   ├── provider.mjs
│   ├── review.mjs
│   └── runtime.mjs
├── src/
│   ├── KubaiIcon.tsx
│   ├── Machine.jsx
│   ├── Mascot.jsx
│   ├── ObjectIcon.jsx
│   ├── Penguin.jsx
│   ├── Portal.jsx
│   ├── Resizer.jsx
│   ├── Sidebar.jsx
│   ├── StepsCard.jsx
│   ├── Studio.jsx
│   ├── Think.jsx
│   ├── Welcome.jsx
│   ├── clean-orb.jsx
│   ├── common.jsx
│   ├── data/
│   ├── hub.css
│   ├── icons.jsx
│   ├── kubai-data.ts
│   ├── main.jsx
│   ├── portal.css
│   ├── privacy.mjs
│   ├── sidebar.css
│   ├── single.jsx
│   ├── steps.css
│   ├── studio.css
│   ├── think.css
│   └── welcome.css
├── start.sh
├── test/
│   └── tuntun-11to16.test.mjs
└── vite.config.mjs
```

</details>

## 合规与红线

- **不使用任何真实学生信息**：用虚构昵称与公共地点演示，手机号、课表、宿舍号不属于任务卡字段。

## 截图

当前仓库未收录演示截图。可按上面的步骤在本地工作台复现。
