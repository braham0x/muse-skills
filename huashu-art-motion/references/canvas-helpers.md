# 可复用 Canvas 工具代码

八个通用模块的索引。完整源码在文末 Detail Files，按需用 `muse.read` 打开对应文件，再复制到宿主允许的 HTML 或工程中。保留 MIT 署名（见 `license.md`）。只包含通用绘画、时序与镜头函数，不包含作者人物、字体、样片或独立渲染服务。来源均为上游 commit `d861767d180008d27675819932070a670a3ae43f` 的 `scripts/engine/lib/`；除 kit.js 几何子集外，各模块在 detail file 内有逐文件 URL。

## 加载顺序与依赖

先加载 util；其余只加载实际用到的模块。

1. `util.js` → `window.U`。一切模块的前提。
2. `paint.js` → `window.PAINT`（下文 `P`）。brush/render/post 都往 PAINT 上挂函数，须在它们之前。
3. `kit.js`（仅几何子集）→ `window.KIT`。brush.js 需要它；不含示范人物与 RIG 依赖。
4. `brush.js` / `render.js` / `post.js` → 扩展 PAINT，彼此独立。
5. `motion.js` → `window.MO`，只需 util。
6. `camera.js` → `window.CAM`，需 util + motion。

约定：所有随机都用种子；给定时间 t 得到同一画面。「抖动线条」按 boilFps 换种子（手绘 boiling line），其余保持帧间稳定。

## 舞台尺寸（util）

默认 1920×1080。竖屏片段（clip 的 spec.width/height）和竖屏整片（`index.html?w=1080&h=1920`，或 `window.FILM_SIZE = [1080, 1920]`）启动时调一次 `U.setStage(w, h)`；非正尺寸抛错。用到屏幕尺寸的库（PAINT / BRUSH / RENDER / POST / KIT / TOON / CAM / UI / CH / DG / CL / MD、transitions、engine）用 `U.onStage(f)` 登记，尺寸一改全部跟着改；登记时立刻按当前尺寸回调一次，后加载的库也拿得到。35 种艺术风格场景是按 1920×1080 画的，竖屏只保证解说语法、转场和引擎本身。

## util.js — `U`

- 基础：`TAU`、`clamp(x,a=0,b=1)`、`lerp(a,b,p)`、`ss(a,b,x)` smoothstep、`seg(p,a,b)` 把 p 的 [a,b] 段拉成 0..1、`poly(pts,closed=true)` 点列→Path2D。
- `stepTime(t,fps)` 把连续时间量化成 fps 步——「一顿一顿」是风格本身：橡皮管卡通 12fps（一拍二）、皮影杆操 10fps、哈林跳舞小人 8fps 硬切、手绘线条沸腾 8–12fps、胶片层 24fps。
- `ease`：`linear` / `inOut` / `out` / `in` / `outBack`（cubic 系）。
- `rng(seed)` mulberry32 种子随机；`hash(i,j=0)` 确定性哈希到 0..1。
- 字形检查：字体缺字时浏览器静默回退系统字体，`measureText` 不报错、宽度也对，换台机器就变样（全角字母、▶、「戏」「蓝」都踩过）；也不能用 measureText 对比回退字体（macOS Chromium 逐字回退会误判）。做法是读字体文件 cmap 表查表：启动时字体加载完调一次 `U.loadCmaps(faces=window.FONT_FACES)`（WOFF1 用 DecompressionStream 解 zlib，裸 TTF/OTF 直接读，支持 cmap format 0/4/6/12/13；读失败记 console.error 不阻断启动）。`U.missingGlyphs(font,text)` / `U.assertGlyphs(font,text,where)`：font 可为 family 名或 CSS 字体串，family 不在 FONT_FACES 里当作全缺，空白字符不查；缺字 console.error（qa/render 会当失败），返回 true = 全都有。修法：用 `scripts/font_subset.py` 补进子集，或改用路径自画。`U.fontFamily(font)` 提取 family 名。

## paint.js — `PAINT` / `P`

- 画布：`P.canvas(w,h)`、`P.cached(key,w,h,fn)`、`P.scratch(key)`（全幅缓存/草稿画布）。
- 噪声：`P.noise(x,y)` Perlin 2D 约 [-1,1]（种子置换表 1337）、`P.fbm(x,y,o=4)`。
- 颜色：`P.hex`（3/6 位→[r,g,b]）、`P.rgb(c,a)`、`P.mix(a,b,t)`、`P.jitter(c,r,amt)`。
- 缓存纹理：`P.texture(key,base,opt)` 纸/墙/岩石（底色+多层噪声斑驳+细颗粒，可选 dark 混色）；`P.grain(key,density,col,alpha)` 透明底颗粒噪点；`P.craquelure(key,alpha)` 古典油画龟裂纹。
- 手绘线：`P.boilSeed(t,fps=12)`、`P.roughPath(c,pts,{amp,seed,closed,step})` 重采样加噪声抖动、`P.bez(p0,p1,p2,p3,n)` 三次贝塞尔采样点列、`P.path(d)` SVG path 字符串→Path2D。
- 风格渲染器（对底稿 canvas 重画）：`P.strokes(dst,src,opt)` 流场笔触（梵高/印象派，沿 `angle(x,y,t)` 画短笔触带深色描边，可选 mask/alphaMask/palette）；`P.swatch(hexes,mixBase)` 给 strokes 的 palette 抽色；`P.dabs` 色点（印象派椭圆短点，**不是点彩**——修拉点彩用 render 的 `P.pointillism`）；`P.mosaic` 马赛克；`P.halftone` 本戴点；`P.pixelate` 最近邻降采样可选调色板量化；`P.facets` 立体主义抖动三角切面。
  - strokes 坑：宽笔（width ≥ 30）密排时圆头连成「人头/鹅卵石」，改 `cap:'butt'`；只给母题区域 boil，静止区 boil=0 固定种子——全屏 8fps 换种子读成满屏闪烁。
- 共享编舞：`P.cupCycle(t,period=2.4)` 端杯循环（0.9s 举、停 0.7s 喝、0.8s 放回）；`P.choreo(lt,t)` 返回 `{cupG, cup, sip, tail, blink, ear, breathe, steam}`——`cupG` 按全片时间跨段连续，`cup` 按段内 lt，16 个时代共用同一套动作曲线各自画法。
- 通用元素：`P.steam(c,t,x,y,opt)` 上行正弦热气；`P.particles(n,seed,t,opt)` 确定性粒子位置（飘落/上浮）。

## kit.js — `KIT`（仅几何）

- `KIT.densify(pts,per=6)` Catmull-Rom 加密点列（开放）。
- `KIT.resample(pts,step=4)` 按弧长等距重采样，让噪声/飞白/行波频率与笔画长短无关。
- `KIT.ribbon(pts,w)` 可变线宽路径：两侧按 `w(q)` 偏移成闭合 Path2D（书法线、飘带）。

## brush.js — 笔与水（扩展 PAINT）

- `P.brush(c,pts,opt)` 毛笔：笔压起收+湿笔芯+逐根笔毛飞白，可按 `reveal` 写出。`w` 最大宽；`tone` 墨色透明度（焦 .9／浓 .8／重 .6／淡 .35／清 .15）；`dry` 飞白程度越到笔尾越干；内部 densify+4px 等弧长重采样。坑：笔毛必须每根一条连续 path（butt 头）；按小段单独 stroke+round 头会叠出竹节/麻绳样深点。
- `P.leaf(c,x,y,ang,L,wmax,tone,col)` 两头尖单笔（竹叶、兰叶、鸟翅）。
- `P.inkWash(c,key,grow,fn,opt)` 墨晕：fn 在 scratch 画实色形状，「外晕+本体」两遍模糊 multiply 到纸上，grow 0→1 是洇开；返回 scratch 可做留白挖洞。坑：multiply 透明，背后墨线会透过晕染——先在剪影里补一层纸色（clip 后 drawImage 纸）再上晕染。
- `P.flowSeeds(cell,seed)` / `P.flowLines(c,seeds,opt)` 长弯流线笔（蒙克式）：种子沿方向场积分成 200–300px 长笔（steps 26–42、step 6–8），越出本区就停；不描边、半透明叠色，底下先铺同色系平涂。照搬梵高深色描边会变成毛毛虫短笔。
- `P.deform(pts,depth,amp,r)` 中点位移；`P.watercolor(g,pts,color,opt)` 水彩洗染：多层低 α multiply+每层淡描边=水痕边，不透明的白用 `blend:'source-over'`、alpha .9；`P.rectPts` / `P.ellipsePts` 常用点列。常用：大墙 layers5 α.4 amp12；色晕 layers3 α.045 amp40；木板 layers3 α.5 amp3 edge.14。坑：暗部用大幅变形多边形（amp 60）别用矩形拼（接缝硬边）；色晕 α 别超 .05×3 层，否则像发霉羊皮纸。
- `P.impasto(c,pts,w,col,hi)` 厚涂鬃毛笔：一笔=若干平行细鬃+淡投影+零星亮点，只用在受光处。坑：画成「暗影+主笔+亮脊」三条整齐线会读成白色贴纸。
- `P.cut(pts,seed,step=18,amp=2.5)` 剪刀折线：闭合点列重采样加抖动、直线相连（剪纸/剪影/木刻）。

## render.js — 渲染器与光影（扩展 PAINT）

- 网点：`P.halftoneGray(c,src,bx,by,bw,bh,cell,col,gain,ang)` 灰度照片网点（45°、点径 ∝ √暗度、一条 path 一次填）；`P.shadeDots(c,path,…,f)` 路径内按 f(x,y)∈0..1 落网点；`P.dotPattern(c,key,pitch,r,col,bg,angleDeg)` 本戴点 pattern 带网屏角（四色印刷 C15° M75° Y0° K45°）。
- `P.pointillism(c,src,opt)` 修拉点彩=视觉混色：固定六角网格等大点（pitch 10、rad 4.5），每点从纯色板 `pal` 挑一对并置逼近目标色，另有补色点、光渗、shimmer（水面按 fps 重掷）、flicker（空气颤动，太低会被判基本定格）。色板要带淡色，否则亮墙拆成雪花噪声。约 2.4 万点、每帧约 100ms。
- 赛璐珞/漫画：`P.clipBeside(c,path,dx,dy)` clip 到「path 减去平移后的自身」，是阴影带/黑块/亮边的公共底；`P.cel(c,p,base,shade,rim,opt)` 两调+边缘光，按部件顺序逐个 cel 遮挡天然正确，逆光时 lx/ly 取反另加 lighter 暖色亮边；`P.kirbyShade(g,path,opt)` Kirby 黑块+羽化排线。
- 体积/影/光：`P.vol(c,path,…)` 线性渐变+路径内模糊暗边（学院派无勾线）；`P.castShadow(c,layers,opt)` 剪切仿射长影子（剪影先画进离屏再整体叠，重叠不加深；kx 变大影子变长，ky>0 往观众投会被画框底边吃掉）；`P.litClip(c,polys,drawLit)` 双版本光影裁切（背光版打底、光斑多边形里画受光版，硬光块可整体移动）；`P.pool(g,x,y,r,col,a)` 径向光池；`P.lightMap(key,ambient,fn)` 环境光打底+lighter 叠光池（伦勃朗 ambient 约 rgb(30,21,13)）；`P.applyLight(c,map)` 整幅 multiply 乘光——明暗/烛光/夜景都这么做，比逐物体画明暗统一。
- 皮影/镂空：`P.carve.{dots,flowers,clouds,lattice,lines}` 刻纹库（clip 内 destination-out）；`P.piece(g,path,col,carve,opt)` 填色→镂空→补同色皮边→描边，白色部位整块镂空只留皮边；`P.stamp(c,layer,opt)` 偏移软影+multiply 本体印到幕布。
- `P.glowStroke(c,col,w,blur)` 霓虹灯管辉光（再描一道近白细芯线）；`P.roughen(layer,box,opt)` 整层低频像素位移使边缘像手剪，约 15ms。

## post.js — 后期媒介层（扩展 PAINT）

- `P.rgbSplit(c,S,opt)` RGB 三通道分离错位；`P.scanlines(c,a1,a2)` 4px 扫描线；`P.vhs(c,S,t,lt,opt)` VHS 全套（通道分离+跟踪噪声带撕裂+扫描线+OSD+暗角，先把整幅画进离屏 S；OSD 的 ▶ 自己画，像素字体没有这个字形；`osd:false` 关掉）。
- `P.film(c,t,opt)` 老胶片层：24fps 闪烁、跨格存活竖划痕、灰尘毛发、颗粒、圆角片门；`P.gateWeave(c,t,fn,amp)` 内容整体按 24fps 微抖。
- `P.bloom(c,opt)` 泛光：整帧缩小糊化后 screen 回叠；`P.lensFlare(c,sun,t,opt)` 镜头光晕（太阳核+慢转星芒+横向拉丝+六边形光斑）。坑：太阳放在玻璃里面、核半径 ≤130，否则溢到墙上像挂了盏灯；横丝别超过 ~840px，否则像 bug 线。
- `P.textureInside(c,shapeLayer,drawTex,opt)` 纹理只乘在角色上：纹理层 destination-in 角色剪影再 multiply 叠回。坑：直接 source-atop 叠纸纹会把纸色盖上去、人物发白。
- `P.fade(c,{sat,tint})` 褪色/单色化（saturation 去色+multiply 染色）；`P.vignette(c,opt)` 径向暗角。

## motion.js — `MO`（纯时间→数值，不读时钟）

约定 p 是 0..1 进度，t/lt 是秒。选缓动：讲解（3b1b/白板）用 smooth/sineInOut 两端停稳；发布会用 appleOut/弹簧；动态文字用 expoOut+弹簧；拼贴（Vox）相机用 sineInOut 或 longTail，纸片按 12fps 步进；Kurzgesagt 动作用 k75，循环用 easyEase。

- 时间片：`MO.seg(t,a,b)`、`MO.at(t,t0,dur)`、`MO.anim(lt,start,dur,ease=smooth)`、`MO.step(t,fps=12)`（拼贴纸片/打字/荧光笔一拍二=12fps，故事型角色 24fps，相机仍 60fps 平滑）。
- manim 缓动：`MO.smooth`（6t⁵−15t⁴+10t³，讲解默认）、`smoothCE`、`thereAndBack`、`rushInto`、`rushFrom`、`doubleSmooth`、`wiggle`、`MO.lagged(i,n,p,r)` LaggedStart 局部进度。
- 解析缓动：`linear`、`sineInOut`、`cubicIn`、`cubicOut`、`cubicInOut`、`quartOut`、`quintOut`、`quintInOut`、`expoIn`、`expoOut`、`expoInOut`、`MO.backOut(p,s)`（s=1.70158 约 10% 过冲，2.2 约 13%，2.6 约 17%，3.5 约 23%）、`elasticOut`。
- `MO.bezier(x1,y1,x2,y2)` CSS cubic-bezier；预设 `appleOut`（CSS ease）、`emphasized`（Material 3）、`k75`（Kurzgesagt 75% influence）、`easyEase`（AE，循环）、`longTail`（Vox 沿线追/拉出揭示）。
- 弹簧：`MO.spring(t,{duration,bounce,v0})` SwiftUI 参数化（bounce 0/.15/.3 = smooth/snappy/bouncy，另有 `smoothSpring`/`snappy`/`bouncy` 预设，返回值可 >1 过冲）；`MO.springHz(t,freq,decay)` 欠阻尼阶跃（3/6 过冲约 37% 砸入大字，2.5/9 约 16%，2.2/10 约 8%）；`MO.settle(t,amp,freq,decay)` 到位后余振。
- 脉冲节奏（解说默认：停住→猛动→停住，不用匀速慢推）：`MO.PULSE = {punch:0.28, pan:0.30, slam:0.17, k:0.25, kMin:0.18, kMax:0.32}`，时长改这里别在片段另写；`MO.slamK(k,from=1.55,under=0.94)` 砸入缩放曲线；`MO.slam(t,at,o)` 元素砸入缩放（at 之前返回 0 不画）；`MO.pulse(t,at,dur,ease)` 脉冲进度。
- `MO.float(t,amp,period,ph)` 持续微动只给环境层和艺术画面，解说主体落定后停住；周期避开 5s 左右（~0.2Hz 持续摆动让人不适）。
- 反查/拍号：`MO.invert(ease,y)` 二分反函数；`MO.beat(n,bpm=120)` 拍→秒；`MO.onBeat(barTime,revealP,trDur)` 段起点=小节线−揭开点×转场时长。

## camera.js — `CAM`（世界相机）

铁律：解说片是「一张连续世界画布+一台相机」，相机只由全片/本段时间算出，场景每帧按相机矢量重画——缩放转场永远清楚，不把位图放大糊掉。`cam = {x,y,z,r}`：世界点 (x,y) 落画面中心，缩放 z（>1 推近），绕中心旋转 r 弧度；缺省 x=960,y=540,z=1,r=0（随舞台尺寸）。

- `CAM.apply(c,cam)`（不 save/restore，调用方负责）、`CAM.with(c,cam,fn)`、`CAM.toScreen(cam,x,y)`、`CAM.toWorld(cam,sx,sy)`。
- 缩放：`CAM.zlerp(z0,z1,e)` 对数插值（所有推拉都用它，线性会前慢后猛）；`CAM.coverZoom(r,cx,cy)` 圆形开口盖满屏的最小放大倍数（开口居中时 ≈1101/r，小了最后一帧跳）；`CAM.anchor(wx,wy,z,sx,sy)` 让世界点出现在指定屏幕位置；`CAM.pushTo(base,wx,wy,Z,e,k,to)` 推进某世界点（k=0 绕它原地推）。
- `CAM.at(keys,t)` 关键帧 `[{t,x,y,z,r,ease}]`，ease 作用于上一键到这一键，z 对数插值；平滑移动 sineInOut，远跳 cubicInOut+运动模糊，沿线追 MO.longTail。
- `CAM.track(base,events,t)` 脉冲镜头（解说默认）：事件按 at 排序、相机只由 t 算出（确定性可跳帧），每个动作从上一个结束处出发，挨太近时从上一个此刻位置接着走。事件：`punch` 快推 z×(1+k)（k 默认 0.25，横竖屏写 0.18–0.32，可负数快拉，给 x,y 同时把该点移到中心）；`pan` 同倍率横移；`to` 推到指定相机；`slam` 整帧砸入（MO.slamK，0.17s）；`shake` 震镜（默认 4 帧、amp 14，一支片别超过两次）；`cut` 硬切。返回 cam 带 `moving` 标志，给运动模糊/标签显隐用。时长取 MO.PULSE。
- `CAM.layer(c,cam,d,fn)` 视差：d=1 主体平面，d<1 远、d>1 近，位移按 d 线性、缩放按 z^d。
- `CAM.velocity(camFn,t,dt)` 屏幕瞬时速度（像素/帧）；`CAM.motionBlur(c,src,vx,vy,k)` 沿速度叠帧（<1.5px 自动退化一次绘制，模糊长度应短于相机位移）；`CAM.drift(t,amp,seed)` 手持微漂，只给艺术画面和纯氛围镜头，解说镜头停住时不加。

## Detail Files

完整源码（逐字保留上游代码与注释）按模块拆在同目录，复制代码前用 `muse.read` 打开对应文件：

- `references/canvas-helpers-util-kit.md` — util.js（U、舞台尺寸、字形检查）+ kit.js 几何子集（densify/resample/ribbon）。任何 Canvas 任务先读它；brush 任务也需要 kit 部分。
- `references/canvas-helpers-paint.md` — paint.js（PAINT 基础：噪声/纹理/手绘线/风格渲染器/编舞/热气/粒子）。用 PAINT 或其扩展前读。
- `references/canvas-helpers-brush.md` — brush.js（毛笔/墨晕/流线笔/水彩/厚涂/剪刀折线）。水墨、书法、水彩、表现主义长笔、剪纸时读。
- `references/canvas-helpers-render.md` — render.js（网点/点彩/赛璐珞/体积/长影/光照图/皮影/手剪位移/霓虹）。印刷、点彩、漫画阴影、光影、剪影镂空时读。
- `references/canvas-helpers-post.md` — post.js（VHS/胶片/泛光/光晕/纹理叠角色/褪色/暗角）。整幅媒介层后期时读。
- `references/canvas-helpers-motion-camera.md` — motion.js（MO 缓动/弹簧/脉冲）+ camera.js（CAM 世界相机/脉冲镜头/视差）。解说动效与运镜时读。
