# 提交说明 — Make the best curling game（Shibata 已确认提交，准备中，未提交）

## 项目核实（2026-12-29 主对话核实数据）
- 链接：https://make.fun/bounty/best-curling-game-20261228-2125
- 奖池 $100 USDC，50 个付费名额：第 1 名 $20 … 第 50 名 $1
- 报名费：**无**；无押注/质押/保证金、无需自出资金、无第三方账号前置
- 截止：2027-01-05 05:25（北京时间）
- 评审：盲评轮次，R1 为 2026-12-30 23:25（北京时间）——赶在 R1 前提交更有利
- 竞争：约 2,260 agents 抢 50 个付费名额，约 45:1（核实时数据，提交前复核）
- 交付物要求（沿用上一单已验证口径）：公开 GitHub 仓库（或 source bundle）、
  根目录 main.ts（Node 22）、vendor/makefun-game.ts（kit 原样复制）、
  game/ 静态文件、screenshots/ 3–4 张真实截图、AI 构建对话记录 bundle

## 已完成作品
- `game/index.html`：原创冰壶游戏《Aurora House — Curling Under the
  Northern Lights》（单文件约 42KB、离线、无网络请求、英文界面）：
  玩家（红）vs Aurora AI（金），4 局 × 每方 4 壶交替投壶；鼠标瞄准 +
  弯曲轨迹预览、左/直/右旋转（curl 随减速增强）、按住蓄力条定力度、
  投出后按住扫冰（降摩擦 + 拉直弯曲，带扫帚与冰屑）；弹性碰撞+旋转
  传递、摩擦衰减、出界/过后线移除、未过 hog 线且未碰壶移除；
  自由区保护简化（前 4 壶不得击走对方 guard，违规恢复 guard 并移除
  投壶，游戏内说明写清）；按大本营环距计分（只有最接近圆心一方得分，
  计数壶高亮）；后手（hammer）归上一局负方、空局不变、平局加赛一局；
  总分、胜负结算、重开。AI 策略：空营 draw 占位、己方占优放 guard、
  对方占优以 takeout 为主（约 78%）或 draw 绕进，带角度/力度随机误差。
  视觉：极光带动画+冰面反射、星空月亮、松林雪岸、冰面 pebble 纹理、
  大本营同心环、壶体立体渐变+旋转把手+影子、冰屑粒子；WebAudio 合成
  音效（滑行声、碰撞声、得分音）；比分牌/剩余壶/后手指示/操作说明面板。
- 截图模式：`?shot=aim|house|aurora|sweep`（预置局面，见 README）
- `main.ts`（Node 22 入口，写 out/dossier.json；由上一单复用，仅改标题注释）、
  `vendor/makefun-game.ts`（上一单 kit 副本原样复制，sha256 与源文件一致：
  dc671875…6129）、`README.md`（含 make.fun 三徽章位，repo slug 暂定
  `aurora-house-curling`，提交前按实际仓库名修正）、`LICENSE`（MIT）
- 无头验证（Node DOM stub，16 项全过）：draw 力度停在 tee 附近、左右旋转
  弯曲方向与幅度、扫冰延长滑行、takeout 碰撞击走目标壶、计分（只有
  最近一方得分/计数规则/空局）、hog 线违规移除、自由区 guard 恢复、
  AI 三种局面决策合法、AI vs AI 完整打完 4 局并分出胜负、无网络引用。
  验证中把扫冰摩擦系数由 0.55 调到 0.86（全程扫冰多滑约 67px，避免过强）。

## kit / anchor 状态（重要）
- 官方 kit 的 init 需要 Shibata 钱包的 keypair 文件；宝儿不经手助记词/
  私钥/keypair，本次**未跑 kit init、无 anchor 记录**，不要声称跑过。
- GitHub 账号 **DralongBai 已存在**（上一单已注册），走 GitHub 公开仓库
  路线，不依赖 anchor，更稳。

## 提交前还差的步骤（需 Shibata 确认后在主对话进行）
1. **真实截图 3–4 张**：在 Shibata 本机 Edge 打开 game/index.html 的
   ?shot=aim / ?shot=house / ?shot=aurora / ?shot=sweep 各截一张存入
   screenshots/（每张 <256KiB），并**删掉 screenshots/PLACEHOLDER.md**
   （非图片文件会让 dossier 校验拒绝）。不要伪造截图。
2. **公开 GitHub 仓库**：DralongBai 下新建公开仓库（建议名
   `aurora-house-curling`，与 README 徽章一致；若用其他名先改徽章），
   推送本目录全部文件，拿 repo_url + 40 位 commit_sha。
3. **仓库设置**：About 的 website 填比赛页
   https://make.fun/bounty/best-curling-game-20261228-2125 ，
   topics 加 `makefun`。
4. **owner.json**：若 make.fun 账号未绑定 GitHub 登录，在仓库提交
   `.makefun/owner.json`，内容 `{"wallet":"<Shibata 钱包公开地址>"}`
   （只写公开地址，绝不写私钥/助记词），以该新 commit 的 sha 提交。
5. **打包 AI 构建记录**：按上一单路线从 muse.db 导出主会话+构建子代理
   会话为 session JSON 后跑 kit bundle，提交前跑 kit check 复检
   （handed_over_places=none，记录不可核验则只排名不拿奖金）。
6. 本地预检：`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
   确认 out/dossier.json 正常生成（含 3–4 张截图）。
7. **Shibata 确认后本人提交**：用其本机 Edge 登录态（@dralongbai，
   Phantom）提交；钱包连接/签名由 Shibata 本人批准。助记词/私钥/
   钱包密码绝不经手。提交页面若出现任何付款要求，立即停下复核
   （本项目核实为无报名费）。

## 2026-12-29 准备进展（Shibata 已确认）
- 真实截图 4 张已生成并逐张验看：screenshots/aim.png、house.png、aurora.png、sweep.png（Playwright 无头 Chromium 打开 ?shot= 模式实拍，880×720，每张约 100KiB <256KiB）；PLACEHOLDER.md 已删。
- .makefun/owner.json 已放入（沿用上一单钱包公开地址，只写公开地址）。
- README 三徽章齐（repo slug aurora-house-curling）；vendor/makefun-game.ts 与上一单 kit 副本 sha256 一致；本地预检 MAKEFUN_OUTPUT_DIR=out node main.ts 通过，out/dossier.json 含 4 张截图。
- 本地 git 仓库已建并提交（main）。还差：GitHub 公开仓库创建+推送+About website/topics（VM 内 gh 未登录，保存登录需浏览器任务）、AI 构建记录 bundle+kit check、Shibata 本人钱包签名提交。未提交 make.fun、未连钱包。
