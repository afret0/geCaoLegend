# geCaoLegend 项目说明

单文件 HTML5 割草游戏（传奇题材，Vampire Survivors 式）。全部游戏代码在 `index.html` 一个文件里：CSS + DOM 覆盖层 + 一段脚本，零依赖、零网络，`file://` 双击与 WebView `loadUrl` 均可运行。**不要引入构建工具、框架或外部资源**；入口文件名保持 `index.html`。

## 改动必须遵守的契约

- **只打视野内**：索敌走 `nearestEnemy` / `aliveEnemies`（都过 `inView(e)` 过滤），伤害统一入口 `damageEnemy` 开头有 `if(!inView(e))return` 闸门，弹体出屏即销毁。新增技能/伤害来源必须复用这些入口，不要绕过闸门直接改 `e.hp`。`inView` 容差 = 怪的半径（露边即算可见），依赖实时 `W/H`（窗口 resize 会更新）。
- **对象池**：enemies 320 / projs 220 / orbs 320 / zones 40 / parts 320 / texts 90 / effects 72 / items 16，`alloc(pool)` 拿不到就放弃生成（不扩容不加数组）。新增每目标多特效的技能时先估池峰值（先例：施毒术每目标 2 特效把 effects 池从 30 顶到 48；冰咆哮每目标 1 个 shards 冰刺再顶到 64；流星火雨逐颗落地爆炸每轮峰值 ~7 个再顶到 72）。
- **平衡数值是用户确认过的设计**，不要自行调整：WIN_TIME=1800、开局 fireball Lv1、DMG_SCALE_CAP=3、怪物 hp 14/45/90/170/300/520/850、精英 6 倍血上限 6 只同屏、xpNeed=round(5+(lv-1)*6+(lv-1)^1.6*2)。改动数值先问用户。
- **技能等级成长（用户 2026-12-10 确认）**：数量/距离每级 +1、单发伤害下调，Lv1/Lv5 总强度≈重塑前、中段略强：火球/落雷/火符/召唤兽/流星/火墙数量 = lv（流星每颗各自随机目标、每跳伤害查表 [24,16,13,12,12]；火墙每跳 [8,6,5,5,5]，lv>1 环形围身半径 80、lv1 脚下）；狮子吼震退 = 120×lv px（**1米=120px**，精英 ½、BOSS ⅓）；冰咆哮 r=100+20lv；治愈 = lv 血/秒；半月/施毒/雷光原本已每级+1 未动。升级卡显示效果对比（`SKILL_LV_TXT`/`skillUpSub`，单行「白虎 2→3 只」式）。召唤兽待机按序号环绕玩家半径 26（stop=2），防止多只叠成一只看不出数量。
- **道具与统领（用户 2026-12-10 确认，命名用热血传奇原名）**：items 池 16，落地不消失、走近拾取（同 orbs 吸入）。五道具：护身戒指 `G.shield`（免疫整次接触伤，1 层不叠加，重复拾取只提示）、祝福油 `G.power`（下一次 `castSkill` 整轮 ×2 后即耗，半月/白虎不耗不享）、虹魔项链 `G.leechT=30`（吸血在 `damageEnemy` 里累积 `G.leechAcc=min(acc+d*0.02,8)`，update 每帧兑付 `min(acc,8*dt,缺血量)`——上限 8 血/秒是防后期高 DPS 滚雪球的关键，别改成按次封顶）、太阳水（瞬回 20% maxHp）、复活戒指 `G.revive`（**不限叠加**，死亡时自动耗 1 枚原地复活：回 50% maxHp + `G.invT=2` 秒无敌，无敌期接触伤免疫且不耗护身戒指；HUD 💫×n、紫色 `#b48cff`。无限叠是用户知情决策：后期囤戒指≈多条命，平衡风险已提示，别自行加封顶）。掉率：统领必掉 1（虹魔教主固定 leech）、BOSS 必掉 1、精英 20% 额外掉（`randomItem(true)` 排除复活戒指，精英池仍老四件）、普通怪不掉；复活戒指只进统领/BOSS 随机池（五件均分）。统领：`CMD_FIRST=100/CMD_EVERY=75`，COMMANDERS=[白野猪,邪恶钳虫,虹魔教主] 轮换、同屏 1 只（占位则 10s 后重试）、hp=round((350+t*1.5)*0.65*狂暴1.3)、dmg=round(19.2*成长*狂暴1.1)、r27、xp=当前档×2、狮吼击退 0.4 倍、击杀计入普通击杀不动积分公式；`e.cmd/cmdIdx` 字段，`freeEnemySlot` 回收保护含 cmd，美术走 `COMMANDERS[i].art`（drawMonster 优先分支）。改动数值先问用户。
- **新武器数值（用户 2026-12-10 确认）**：烈火剑法（e）扇形 ±0.9rad、伤害 24+8lv、距离 140+12lv、CD max(2,2.6−0.12lv)、索敌上限 240+12lv；疾光电影（r）直线宽 14+怪半径、伤害 20+6lv、长度 380+30lv、CD max(1.5,2−0.1lv)、索敌上限 520+30lv。两者各 1 特效/次施放（slash/beam），索敌全走 nearestEnemy/inView。
- **平衡优先（用户 2026-12-10 明确）**：任何数值、机制改动——包括用户自己提的方案——先评估对整体平衡的影响再动手：技能间 DPS/功能相对强度、生存压力曲线、经验与滚雪球节奏。若用户的方案会损害平衡（某技能碾压或废掉、难度曲线断档、数值膨胀），**必须先提出质疑**：给出量化依据（对比数值或浏览器模拟数据）与替代方案，讨论定稿后再实现；质疑后用户仍坚持的，按当轮指示执行，但交付说明里记录平衡风险。纯视觉/文案改动不涉数值机制的免评估，回归验证照跑。
- **一次性道具不进选卡池（用户 2026-12-10 确认）**：升级/宝箱三选一卡只放永久成长（新技能/技能升级/装备进阶/恶魔契约）；所有一次性效果道具只走地面掉落。金创药（回 30% 血卡）已因此从卡池移除（`pickCard` 的 heal 分支保留但不再被抽到）。新增消耗品一律做成掉落道具，不加卡。
- **选卡刷新是用户确认过的设计**：每次选卡界面（技能/装备/宝箱连升共用）共 1 次免费刷新，每张卡正下方各一个按钮、任选一张单独刷新（未选中的两张 DOM 原样保留，不跟随重绘）；新卡避开当时屏上三张（按 kind+skill/gear 键排除），全空退回不避；用完后所有按钮置灰显示「刷新已用完」。改动先问用户。
- **技能特效传奇风（用户 2026-12-10 确认）**：火球=火焰彗星、灵魂火符=黄纸朱砂符（弹体渲染按 `projs.kind` 分支：'fire'/'paper'/默认 orb，`fireProj` 末位可选参数）；雷电=粗蓝白三层描边天雷；狮子吼=金色双环+径向气流；地狱雷光弹射落点带电火花；治愈术回血时上升金绿光点（`G.healT` 每 0.6s 一颗）；半月=银白双色月牙。**火墙特效用户否决改动**（传奇火墙太晃眼），保持现有柔和版。
- **特效渲染**：`spawnEffect(x,y,r0,r1,life,kind,color)` 存的是 `r0/r1`，没有 `.r` 字段（曾因误读 `e.r` 得 NaN 导致流星火雨动画整段静默消失）。新 kind 在 render 的 effects 循环里加分支。r0/r1 语义按 kind 自定义：'mwarn' r1=预警圈半径；'meteor' r0=坠落高度、r1=水平漂移，life 归零时在 effects 更新循环里触发落地爆炸（ring/flash/火星/震屏 G.shake/音效 mhit）——特效到期事件是流星逐颗落地的驱动，别删；'slash' r0=朝向弧度、r1=斩击半径；'beam'/'chain' 都走 `strokeJag(x1,y1,x2,y2,k,amp,forks)` 画传奇折线闪电（锯齿主链+分叉小火花，端点不偏移，判定不变；beam amp9/3叉、chain amp8/2叉。用户 2026-12-10 确认：疾光电影替代光棱坦克式直线；地狱雷光**保留弹射机制只换电视觉**，环形 AOE 方案已否决，别再改机制）。**视觉舒适基线（用户 2026-12-10 反馈玩久晃眼后调低）**：受击闪白一律提亮自身色而非全白——像素路径 `bakeSprite` 闪白帧用 `source-atop` + `rgba(255,255,255,0.55)`（别改回 source-in 纯白剪影），矢量路径 `mc` 用 `shade(c,0.55)`，杜绝全屏白色频闪；bolt/beam/chain 三层 alpha 0.22/0.5/0.75、flash 0.16、ice 白核 0.35；流星震屏 +1.1 封顶 3；普通伤害数字暖纸色 `#e6d9b8`（暴击金/BOSS 橙不变）。新特效按此低亮度基线写，不要再加全白高亮/强频闪。
- **画布尺寸**：`#cv` 的 CSS 必须锁定 `width:100vw;height:100vh`，backing store = W×H×DPR（DPR=min(devicePixelRatio,2)）。曾因只写 `inset:0` 未锁 CSS 尺寸，canvas 按属性尺寸（W×DPR）当 CSS 像素铺开，Retina/高 dpr 下画面放大 2 倍、玩家跑出屏幕右下角；无头截图验证用 dsf=1 或临时重写 `ctx.setTransform` 放大，别直接用 deviceScaleFactor>2。
- **召唤兽视觉主题（用户 2026-12-10 确认「召唤白虎 + 要酷炫」）**：白虎神兽 = 冰蓝灵焰（背鬃/尾尖）+ 双层旋转法阵（蓝外金内虚线弧）+ 发光纹路 + 金色「王」字额纹 + 剑齿 + 移动残影/扑击月牙斩，全部在 render 的 pets 循环内画，不占对象池；步态用 `p.stride/p.gaitAmp`（updatePets 累积）。火墙 zone 是柔和径向余烬 + 慢速火苗（~2rad/s 微光），别再引入高频大面积闪烁（用户嫌晃眼）；流星 zone 的快闪是刻意保留的冲击感，两者分支独立。
- localStorage key：`gcl_name` / `gcl_board_v1` / `gcl_mute`，不新增持久化 key 除非用户同意。
- **防缓存开局链**：http(s) 下点开始/再来一局/重新开始（含回车）走 `freshStart()` → `location.replace(path+'?t='+Date.now()+'&go=1')` 强制取最新 HTML；页面加载检测到 `go=1` 即 `history.replaceState` 清参并自动 `startGame()`。`?t/go` 是瞬态 URL 参数，不算持久化 key；`file://` 与 WebView 不刷新直接开局（零网络契约）。自动开局后 AudioContext 无手势处于 suspended，靠窗口级 pointerdown/keydown 一次性 resume，勿删。

## 验证方法（改完必跑）

```bash
awk '/<script>/{f=1;next}/<\/script>/{f=0}f' index.html > /tmp/gcl_check.js && node --check /tmp/gcl_check.js
```

浏览器加速模拟（集成浏览器打开 `file://` 后在 page.evaluate 里跑，顶层 const/函数可直接访问，游戏状态挂在 `window.__G`）：

```js
startGame(); AU.muted=true; G.hp=G.maxHp=1e9;
while(G.t<180){ if(G.state==='play')update(0.05); else if(G.state==='levelup')pickCard(0); else break; }
```

- 回归基准（全技能 Lv3、180s、随机选卡）：约 270~290 杀、Lv6~10（多数 8~9）、2 BOSS、屏外击杀必须为 0（2026-12-10 移除金创药卡后复测 5 次 278~287 杀；等级波动来自经验 orb 拾取运气，单次 Lv6 不算回归）（劫持 `killEnemy` 校验 `Math.abs(e.x-G.px)<=W/2+e.r`）。基准条件缺一不可：开局 `for(const id in SKILLS)G.skills[id]=3;syncPets()`、选卡用随机下标；裸 `startGame()+pickCard(0)` 实测 ~257 杀/Lv11，不落入区间，是条件不同不是回归。
- 单次 evaluate 内同步跑完模拟；rAF 循环在两次 evaluate 之间会继续跑，站桩玩家会死，跨调用的断言不可靠。
- 截图定格：直接 `G.state='pause'`（不调 setPause，避免弹暂停覆盖层）。
- 测试后 `localStorage.removeItem('gcl_board_v1'); localStorage.removeItem('gcl_name')` 清成绩，再关页面。

## 发布（每次任务完成后自动执行，用户 2026-12-10 授权的常设约定）

- 验证通过后把最新 `index.html` 发布到测试站 **https://tool.kekeyuyin.com/gecaolegend/**，无需逐次确认；`git commit` 仍需用户逐次确认（发布的是工作区版本，先发布后提交是正常顺序）。
- 通道沿用先例：`scp index.html root@test-ecs.kekeyuyin.com:/root/wheel/tool/www/gecaolegend/index.html`。test-ecs 的 Caddy 已把 `tool.kekeyuyin.com` 指向 `/root/wheel/tool/www`，覆盖文件即生效，**禁止改 Caddy 配置或重启服务**。
- 发布后必须公网校验：`curl -s https://tool.kekeyuyin.com/gecaolegend/ | md5` 与本地 `md5 -q index.html` 一致才算完成。
- 只读任务不发布；验证失败不发布。开局强刷（见契约「防缓存开局链」）保证测试人员拿到最新包。

## 提交

- 公开仓库 `github.com/afret0/geCaoLegend`，main 分支；commit message 中文短描述 + `Co-authored-by: Copilot` trailer。
- 本仓库是纯静态页，无构建/测试命令，语法检查 + 浏览器模拟即完整验证；出包 = 上面的 scp 发布。