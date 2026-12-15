# UE 植被规划与选件（全文落档）

落档日期：2026-12-14（全文落档，实施并入 leviyuan Phase 2）。

> 来源视频：https://www.douyin.com/video/7701287177346501926
> 原稿目录：`~/workspace/douyin-ue-vegetation/`，2026-12-14 ken 令植被全文一并补进游戏开发文档。
> 后续状态：UE 植被实施已并入 leviyuan Phase 2，开发 D1 id 168 交付 R32 并已部署 https://game.jpedu.asia/ ；首批 24 件、3 套共享图集、草花 seed+density 0 B 基线、45 m 裁剪，待 ken 手机真机验帧率与观感。

---

## 一、给前端game开发：植被规划全部

# 给前端 game 开发：UE 植被规划（全部）

ken 原话：「这样也放进我的那个 前端 game 他去思考看哪一些可以写进去的」「这一些全部都告诉他」

请开发深度思考后回：下面哪些能写进咱们前端 game、怎么写、哪些不适合/要改、增量多少；先回方案探讨，不要直接改代码，等 ken 定。

## 来源与主线
魔灯游戏场景第113集《UE地编干货|3A游戏场景中植被是如何规划的》，时长03:02，抖音 https://www.douyin.com/video/7701287177346501926
提取方式：逐段读画面烧录字幕总结，少数短连接句未读清，不作逐字稿保证。

1. 常见错误：照原画逐个把植物全做出来，资产乱、周期长、很多用不上。
2. 正确顺序：先做植物资产规划，再建模；用最少资产做最大场景效果。
3. PBR植物：模型可不极复杂，靠模型形态、材质、法线细节与光照，表现叶片厚度、圆润感、受光材质变化。
4. 按原画分类，第一类最优先地面小植物（草、花、芦苇、小型蕨类），数量多、决定自然感，先建地面植物库。草做高度/弯曲方向/颜色变体；花艺术加工放大识别度做远处焦点；芦苇小叶片同贴图组合。
5. 贴图拆3张：第1地面植物（草花芦苇小型植物），第2树叶（树木大型叶片），第3灌木藤蔓（补层次）。
6. 好处：方便管理后期好改、同一套重复使用利用率高、符合模块化资产搭世界流程。优秀场景靠合理规划，不靠堆资产。

## 套现有模型库的实查结果
数据：xyzt-fds-game/assets-identified/catalog/catalog.csv（1,570件，植被类标310件）
- 植被类310件里约172件其实是岩石/悬崖/石桥/石阶等石作，单独成石作类，不占植被预算。
- 真植物：地面小植物约31件、树木约79件、灌木10件。
- 灌木被误分在「载具」类9件＋「道具」类1件，按植被类筛会漏。
- 藤蔓/常春藤/绿篱全库0件，是缺口：补1–2件ivy贴墙，或灌木贴墙根＋竹篱笆过渡。
- Kenney系尺寸偏小（草高约0.25m、树高1.1–2.1m）需放大约3倍；reodesuxz/kobo系接近真实尺寸（樱花约4.1m、杉树约8.6m），混用先统一缩放基准。

### 第1类 地面小植物（最优先）
- 草：grass.glb(132面)、grass_large.glb(224)、grass_leafs.glb(36)、grass_leafsLarge.glb(144)、plant_flatShort.glb(44)、plant_flatTall.glb(32)，靠高低/朝向/颜色变体实例化撒布
- 花：flower_red/yellow/purple A/B/C 共9件(76–154面)，放大2–3倍做焦点
- 芦苇高草：shinrei_susuki_grass_01.glb(384面,高1.43m)、moat-reed-clump-dd6b60.glb(606面,在道具类)
- 点缀：mushroom_redGroup/tanGroup(各144面)；crops_leafsStageA/B 农田才用

### 第2类 树叶/树木
- 行道：tree_default(114)、tree_oak(196)、tree_tall(72)、tree_thin(228)，放大3倍约3.5–6m
- 真实尺寸：sakura_tree(136,高4.13m)、cherry_tree(80,3.9m)、maple_tree(60,3.45m)、pine_tree_japanese(80,3.21m)、shinrei_sugi_tree_01(260,8.57m)、bamboo_cluster(268,3.8m)
- 针叶背景林：tree_pineTallA–D、tree_pineRoundA–F 挑3–4款
- 棕榈只小岛：tree_palm/palmTall/palmBend
- dark/fall同款变色先不进，同一模型换材质色代替（共用资源）

### 第3类 灌木藤蔓
- plant_bush(32)、plant_bushSmall(16)、plant_bushLarge(60)、plant_bushTriangle(30)、plant_bushLargeTriangle(39)、plant_bushDetailed(104)
- hana_bush(60)、azalea-bush-7bb14d(1011,开花焦点慎撒)、potted-shrub-43bd21(530,盆栽)
- SM_KH_FlowerBush_Pink_A 无尺寸面数数据，进场景前先验
- 藤蔓无件，见上缺口

### 首批最小集约24件
地面：grass、grass_large、grass_leafsLarge、plant_flatTall、flower红/黄/紫各1、susuki高草
树：tree_default、tree_oak、tree_tall、sakura_tree、maple_tree、pine_tree_japanese、bamboo_cluster
灌木：plant_bush、plant_bushLarge、plant_bushTriangle、hana_bush、azalea-bush
其余留库作变体，按需再加。

## 对咱们 game 的用处（请开发逐项判能不能写进去）
1. 场景不秃不假：草花撒地面、灌木贴建筑与地面接缝、树撑街道公园体量。
2. 存储分工：树/灌木一位置一模型存坐标+模型号；草花数量大不能一簇一条，靠种子+密度生成、只存差异。64m chunk内撒几千簇草的存法请一并设计，与正在探讨的一位置一模型/种子差异存储对齐，不要另起一套。
3. 手机性能：约24件靠缩放/旋转/换色变出几千实例，贴图3类；310件全塞会爆内存加载且画面乱。
4. 请回：哪些写进去、落在哪（前端渲染/撒布/存储字段）、缩放基准怎么统一、藤蔓缺口怎么补、增量字节预估、手机帧率影响。先方案后代码。

## 原视频（ken 令一并告诉开发）
- 作者：魔灯游戏场景（ModengGame），合集·魔灯班技术分享 第113集
- 标题：UE地编干货|3A游戏场景中是植被是如何规划的？
- 时长：03:02
- 抖音原链接：https://www.douyin.com/video/7701287177346501926
- 分享短链：https://v.douyin.com/gGZcaUA2PZE/
- 封面字：知识卡片 / 地编美术基础 / 植被贴图规划
- 说明：原视频文件未下载（抖音不给直链），请开发点原链接看原片，与上面提取总结对照；提取为逐段读烧录字幕的总结，少数短句未读清，以原片为准。

---

## 二、UE植被规划第113集提取总结

# UE地编干货｜3A游戏场景植被规划（提取总结）

- 来源：魔灯游戏场景（ModengGame）第113集，合集·魔灯班技术分享
- 时长：03:02；抖音：https://www.douyin.com/video/7701287177346501926
- 分享短链：https://v.douyin.com/gGZcaUA2PZE/
- 提取方式：浏览器逐段读画面烧录字幕（约每2–5秒采样、去重）；少数短连接句未读清，不作逐字稿保证。原文件未下载（第三方解析需 ken 批准，未执行）。

## 主线
1. 常见错误：照原画逐个把植物全做出来，结果资产乱、周期长、很多用不上。
2. 正确顺序：先做植物资产规划，再建模。
3. PBR 植物：模型可不极复杂、局部可不完全规整；靠模型形态、材质、法线细节与光照，进引擎后效果仍好。相比纯手绘，更真实表现叶片厚度、圆润感与受光材质变化。
4. 按原画需求分类；第一类最优先是地面小植物（草、花、芦苇、小型蕨类等），数量多、决定自然感，先建地面植物库。
   - 草做高度、弯曲方向、颜色变化等变体。
   - 花不完全按现实比例，艺术加工强化识别度，远处形成视觉焦点。
   - 芦苇与小型叶片不必单独做太多，可同贴图组合使用。
5. 贴图拆 3 张：
   - 第1张 地面植物：草、花、芦苇、小型植物
   - 第2张 树叶：树木、大型叶片
   - 第3张 灌木和藤蔓：增加场景层次
6. 好处：方便管理、后期修改简单；同一套重复使用、提高资源利用率；符合模块化资产搭世界的项目流程。
7. 资产思维：先想场景需要哪些植物、哪些可共用资源，用最少资产做最大场景效果；优秀场景靠合理规划，不靠堆资产。

---

## 三、植被3类选件清单（套模型库）

# 植被 3 类选件清单（套现有模型库）

依据：魔灯游戏场景第113集的 3 张贴图拆法；数据：xyzt-fds-game/assets-identified/catalog/catalog.csv（1,570 件，植被类标 310 件）

## 先说清库的真实情况
- 植被类 310 件里，约 172 件其实是岩石/悬崖/石桥/石灯/石阶等石作，不是植物——单独成「石作」类，不占植被预算。
- 真植物主要三块：地面小植物约 31 件、树木约 79 件、灌木 10 件。
- 灌木被误分在「载具」类（9 件）＋「道具」类（1 件），按植被类筛会漏掉。
- 藤蔓/常春藤/绿篱：全库 0 件，是缺口，需补件或用灌木贴墙根代替。
- Kenney 系尺寸偏小（草高约 0.25 m、树高约 1.1–2.1 m），进场景需整体放大约 3 倍；reodesuxz / kobo 系接近真实尺寸（樱花约 4.1 m、杉树约 8.6 m），两套混用先统一缩放基准。

## 第1类 地面小植物（最优先，先建库）
草（做高低/朝向/颜色变体，靠实例化撒布）：
- grass.glb（132面）、grass_large.glb（224面）、grass_leafs.glb（36面）、grass_leafsLarge.glb（144面）
- plant_flatShort.glb（44面）、plant_flatTall.glb（32面）
花（放大 2–3 倍做视觉焦点）：
- flower_redA/B/C、flower_yellowA/B/C、flower_purpleA/B/C（各 76–154 面，9 件全留作颜色变体）
芦苇/高草（水边、路边）：
- shinrei_susuki_grass_01.glb（384面，高1.43m）、moat-reed-clump-dd6b60.glb（606面，在道具类）
点缀：
- mushroom_redGroup.glb、mushroom_tanGroup.glb（各144面，树下/阴面）
- crops_leafsStageA/B（农田/菜地场景才用）

## 第2类 树叶/树木（撑骨架）
行道/城市（放大3倍后约3.5–6m）：
- tree_default.glb（114面）、tree_oak.glb（196面）、tree_tall.glb（72面）、tree_thin.glb（228面）
真实尺寸组（不用放大，和风/公园）：
- sakura_tree.glb（136面，高4.13m）、cherry_tree.glb（80面，高3.9m）、maple_tree.glb（60面，高3.45m）
- pine_tree_japanese.glb（80面，高3.21m）、shinrei_sugi_tree_01.glb（260面，高8.57m，大场景背景）
- bamboo_cluster.glb（268面，高3.8m）
针叶/背景林：
- tree_pineTallA–D、tree_pineRoundA–F（54–262面，挑3–4款即可）
小岛才用：
- tree_palm.glb、tree_palmTall.glb、tree_palmBend.glb（186–200面）
不用全收：dark/fall 同款变色版先不进，同一模型换材质色代替（共用资源）。

## 第3类 灌木藤蔓（补层次）
- plant_bush.glb（32面）、plant_bushSmall.glb（16面）、plant_bushLarge.glb（60面）
- plant_bushTriangle.glb（30面）、plant_bushLargeTriangle.glb（39面）、plant_bushDetailed.glb（104面）
- hana_bush.glb（60面，1.17m宽）、azalea-bush-7bb14d.glb（1011面，开花灌木做焦点，慎撒）
- potted-shrub-43bd21.glb（530面，盆栽，店门口/阳台）
- SM_KH_FlowerBush_Pink_A.glb（无尺寸面数数据，进场景前先验）
- 藤蔓：无件。补法二选一：补 1–2 件 ivy/vine 贴墙，或灌木贴墙根＋竹篱笆过渡。

## 首批进场景的最小集（约24件）
地面：grass、grass_large、grass_leafsLarge、plant_flatTall、flower红/黄/紫各1、susuki高草
树：tree_default、tree_oak、tree_tall、sakura_tree、maple_tree、pine_tree_japanese、bamboo_cluster
灌木：plant_bush、plant_bushLarge、plant_bushTriangle、hana_bush、azalea-bush
其余留库里作变体，按场景需要再加，不一次全塞。
