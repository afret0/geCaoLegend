# geCaoLegend 项目说明

单文件 HTML5 割草游戏（传奇题材，Vampire Survivors 式）。全部游戏代码在 `index.html` 一个文件里：CSS + DOM 覆盖层 + 一段脚本，零依赖、零网络，`file://` 双击与 WebView `loadUrl` 均可运行。**不要引入构建工具、框架或外部资源**；入口文件名保持 `index.html`。

## 改动必须遵守的契约

- **只打视野内**：索敌走 `nearestEnemy` / `aliveEnemies`（都过 `inView(e)` 过滤），伤害统一入口 `damageEnemy` 开头有 `if(!inView(e))return` 闸门，弹体出屏即销毁。新增技能/伤害来源必须复用这些入口，不要绕过闸门直接改 `e.hp`。`inView` 容差 = 怪的半径（露边即算可见），依赖实时 `W/H`（窗口 resize 会更新）。
- **对象池**：enemies 320 / projs 220 / orbs 320 / zones 40 / parts 320 / texts 90 / effects 48，`alloc(pool)` 拿不到就放弃生成（不扩容不加数组）。新增每目标多特效的技能时先估池峰值（先例：施毒术每目标 2 特效曾把 effects 池从 30 顶到 48 才调大）。
- **平衡数值是用户确认过的设计**，不要自行调整：WIN_TIME=1800、开局 fireball Lv1、DMG_SCALE_CAP=3、怪物 hp 14/45/90/170/300/520/850、精英 6 倍血上限 6 只同屏、xpNeed=round(5+(lv-1)*6+(lv-1)^1.6*2)。改动数值先问用户。
- **特效渲染**：`spawnEffect(x,y,r0,r1,life,kind,color)` 存的是 `r0/r1`，没有 `.r` 字段（曾因误读 `e.r` 得 NaN 导致流星火雨动画整段静默消失）。新 kind 在 render 的 effects 循环里加分支。
- localStorage key：`gcl_name` / `gcl_board_v1` / `gcl_mute`，不新增持久化 key 除非用户同意。

## 验证方法（改完必跑）

```bash
awk '/<script>/{f=1;next}/<\/script>/{f=0}f' index.html > /tmp/gcl_check.js && node --check /tmp/gcl_check.js
```

浏览器加速模拟（集成浏览器打开 `file://` 后在 page.evaluate 里跑，顶层 const/函数可直接访问，游戏状态挂在 `window.__G`）：

```js
startGame(); AU.muted=true; G.hp=G.maxHp=1e9;
while(G.t<180){ if(G.state==='play')update(0.05); else if(G.state==='levelup')pickCard(0); else break; }
```

- 回归基准（全技能 Lv3、180s、随机选卡）：约 270~285 杀、Lv8~10、2 BOSS、屏外击杀必须为 0（劫持 `killEnemy` 校验 `Math.abs(e.x-G.px)<=W/2+e.r`）。
- 单次 evaluate 内同步跑完模拟；rAF 循环在两次 evaluate 之间会继续跑，站桩玩家会死，跨调用的断言不可靠。
- 截图定格：直接 `G.state='pause'`（不调 setPause，避免弹暂停覆盖层）。
- 测试后 `localStorage.removeItem('gcl_board_v1'); localStorage.removeItem('gcl_name')` 清成绩，再关页面。

## 提交

- 公开仓库 `github.com/afret0/geCaoLegend`，main 分支；commit message 中文短描述 + `Co-authored-by: Copilot` trailer。
- 本仓库是纯静态页，无构建/测试命令，语法检查 + 浏览器模拟即完整验证；不需要出包流水线。