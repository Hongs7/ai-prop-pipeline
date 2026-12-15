# AI Prop Pipeline

从原画或高模制作游戏道具，在引擎里验收轮廓、材质和实际开销。

**[下载 v1.2.0 技能包](https://github.com/Hongs7/ai-prop-pipeline/releases/download/v1.2.0/ai-prop-pipeline-v1.2.0.zip)**　·　[使用入口](SKILL.md)　·　[写实近景](presets/realistic-closeup.md)　·　[近景实操单](presets/closeup-tests.md)　·　[更新说明](https://github.com/Hongs7/ai-prop-pipeline/releases/tag/v1.2.0)

[![地下储物间的黄昏，斜射的暖光照亮漆罐和蕨叶，4K 渲染](examples/storeroom/dusk-4k.jpg)](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/dusk-4k.png)

**地下储物间 · 黄昏**　Blender Cycles　/　[4K 原图](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/dusk-4k.png)　·　[完整案例与 UE 实拍](examples/storeroom/README.md)

| 三角面分布 · LOD0 | 白模 · 细节光照 |
| --- | --- |
| [![按六类着色的三角网格与面数统计](examples/storeroom/triangle-budget-4k.jpg)](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/triangle-budget-4k.png) | [![保持叶片与刷毛遮罩，显示法线受光的白模](examples/storeroom/detail-lighting-4k.jpg)](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/detail-lighting-4k.png) |
| 55 种网格，69 次摆放，共 147,076 个三角面 | 统一白色材质，保留切线法线与遮罩 |

这是一套可移植的 Markdown Skill。安装包包含六份文档，不附带工程、素材或运行脚本。技能本身无需 API 密钥。AI 根据本机可用的软件和权限执行各阶段，也可以只用它规划流程与检查结果。

*A portable workflow for building game props from reference art or high-poly meshes. Includes reference matching, realistic close-ups and in-engine material checks. Cloud generation is optional.*

## 新版流程

| 阶段 | 先做什么 | 怎样检查 |
| --- | --- | --- |
| 01　设定视距 | 确定机位、标尺、预算及最近观看距离 | 先用一个物件打通导出、导入和回读 |
| 02　拆解结构 | 按制造方式处理截面、孔洞、连接处和承重面 | 同机位看灰模、背面和剪影，确认移除纹理后轮廓仍然成立 |
| 03　分配细节 | 轮廓与负空间交给几何，细纹和浅凹凸交给切线法线 | 用逆光和侧光检查厚度、接缝及双面遮罩 |
| 04　核对五层 | 区分裸金属、油漆和锈皮，按接触位置组织磨损 | 逐层查看基础色、粗糙度、AO、金属度和法线，再做单参数开关对照 |
| 05　确定明暗 | 中性光查重复木结、锈斑与色带，再试主光方向 | 缩小构图检查视觉中心、次要亮物与暗部落点，锁定选中的原图 |
| 06　引擎复验 | 用副本导入，校验正面、尺寸、摆位及依赖 | 重开后并排看原画和实拍，记录面数、材质、贴图与未测项 |

[![基础色、粗糙度、AO 和接触遮蔽、金属度、DirectX 切线法线](examples/storeroom/split.png)](examples/storeroom/channels.png)

[五层并排](examples/storeroom/channels.png)　·　[独立金属度](examples/storeroom/metallic.png)　·　[灰模结构前后对比](examples/storeroom/clay.png)　·　[实拍开关与三角面记录](examples/storeroom/README.md)

## 两种预设

| 预设 | 适用情况 | 验收重点 |
| --- | --- | --- |
| **[原画还原](SKILL.md)** · 默认 | 需要保留原设计的比例、配色和风格 | 正面、轮廓、配件与细节位置。参见 [Cove 家具案例](examples/cove/README.md) |
| **[写实近景](presets/realistic-closeup.md)** | 玩家能靠近观察，或需要复现真实陈列 | 结构、材质边界、使用痕迹与近景反光。参见 [储物间案例](examples/storeroom/README.md) |

单纯要求提高还原度时沿用参考画风。两种预设都先试做一件，结构与导入结果通过复核后再扩展到整批。

## 先看使用条件

| 你想完成的工作 | 推荐环境 | 是否需要生成服务 |
| --- | --- | --- |
| 读图、拆解设计、制定预算 | 能读图和 Markdown 的 AI | 不需要额外的生成服务 |
| 建模、减面、UV、烘焙与 FBX 回读 | Blender 4.3 或兼容版本，具备本机操作权限的 AI 或操作者 | 不需要 |
| 批量整理与数值检查 | 可选 Python 3.10 以上，按任务选装 NumPy、Pillow 等 | 不需要 |
| 关卡导入、碰撞检查与实拍 | 推荐 Unreal Engine 5.5，也可适配其他引擎 | 不需要 |
| 补视图、生成底模或细节法线 | 可选用已授权的图像或 3D 生成工具 | 在线生成需账号、接口或已登录的工具，可能计费 |

**技能本身不请求网络，也不要求填写 API 密钥。** AI 客户端自己的联网方式与费用由客户端决定。只有本地工具链和 AI 都能离线运行时，整个流程才能离线完成。

公开版是给 AI 阅读和执行的工作说明。技能包只含 Markdown，预设也是可读的工作说明。安装包不含示例图、模型、源贴图、引擎工程、账号或可执行脚本。批处理由 AI 结合本机授权工具实现。没有工具权限时，AI 应提供可操作的步骤，并列出尚未执行的检查。

**提供素材前先核对数据边界。** 把图片附到云端 AI 对话时，文件可能就已离开本机。如果素材不能外传，请在经批准的离线环境中使用，或只提供抽象尺寸和文字描述。

## 快速开始

1. 解压 Release 中的 `ai-prop-pipeline-v1.2.0.zip`，保留 `ai-prop-pipeline` 文件夹及其中的 `presets` 子目录。
2. 支持本地 Skill 的客户端可将该文件夹放入自己的技能目录。其他 AI 可直接读取 [SKILL.md](SKILL.md)、[制作指南](PRODUCTION.md) 和 [验收指南](REVIEW.md)，做写实任务时同时读取 [写实近景](presets/realistic-closeup.md)。
3. 提供你有权使用的参考图或模型，说明用途、目标平台、尺寸和输出要求。先让 AI 检查环境，试做一件，再决定是否批量处理。

### 可直接给 AI 的任务

> 使用 ai-prop-pipeline，先检查本机软件、版本和权限。用我提供的原画试做一件道具，正面朝本地 +X，保留轮廓、把手净空和接触点。给出两档三角面预算，比较游戏视距下的差异。先在独立目录验证，不上传素材，不覆盖现有资产。能使用引擎时给我原画和实拍对照，缺少工具时说明哪些步骤还没验证。

> 使用 ai-prop-pipeline 的写实近景预设。先确定最近观察距离、实物尺寸和机位，选一组道具试做。近看需要真实开孔，细纹优先走法线，植被用弯曲叶片和双面遮罩。给我 UE 实拍、灰模与剪影、五层材质、同机位金属度和法线开关图。把面数、材质槽与贴图开销分开写。只在本机处理。

## 换一台电脑或换一个 AI

推荐版本是适配起点。让 AI 先识别可用工具，再把任务映射到本机软件、坐标系、单位、材质通道及导出器。用临时基础几何体完成一次导出、导入和回读。未验证的组合要明确标记。完整的适配步骤见 [SKILL.md](SKILL.md)。

生产输入、临时脚本、检查报告和导出物都保存在使用者本地的独立工作目录。分享技能时只分享经审阅的通用文档。
