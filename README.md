# AI Prop Pipeline · 游戏道具制作与验收

让 AI 根据手头的原画或高模，协助制作低面数静态道具，并用**左侧原画、右侧引擎实拍**核对最终效果。

A Markdown skill for turning reference art or high-poly meshes into optimized game props and reviewing them in-engine. Local tools first. Cloud generation is optional.

[![Cove 阅读角，三件原创低模家具的室内效果图](examples/cove/interior.jpg)](examples/cove/README.md)

**[Cove 家具案例](examples/cove/README.md)**　用一张设计稿制作三件低模，共 9,128 个三角面。上图为 Blender / Cycles 室内展示，下面可直接核对引擎效果。

| 原画 · 文字生成 | Unreal Engine 5.5.4 · 实拍 |
| :---: | :---: |
| [<img alt="三件家具设计稿" src="examples/cove/concept.png" width="420">](examples/cove/concept.png) | [<img alt="三件家具在独立 UE 场景中的实拍" src="examples/cove/ue-cove.png" width="420">](examples/cove/ue-cove.png) |

[![在同一组家具上斜切展示基础色、粗糙度、环境遮蔽与法线](examples/cove/material-split.jpg)](examples/cove/material-channels.jpg)

[四通道全图](examples/cove/material-channels.jpg) · [三角网格](examples/cove/wireframe.jpg) · [拉手布线与法线对照](examples/cove/README.md) · [下载纯文档 Skill](https://github.com/Hongs7/ai-prop-pipeline/releases/download/v1.0.0/ai-prop-pipeline-v1.0.0.zip)

## 先看使用条件

| 你想完成的工作 | 推荐环境 | 是否需要生成服务 |
| --- | --- | --- |
| 读图、拆解设计、制定预算 | 能读图和 Markdown 的 AI | 不需要额外的生成服务 |
| 建模、减面、UV、烘焙与 FBX 回读 | Blender 4.3 或兼容版本，具备本机操作权限的 AI 或操作者 | 不需要 |
| 批量整理与数值检查 | 可选 Python 3.10 以上，按任务选装 NumPy、Pillow 等 | 不需要 |
| 关卡导入、碰撞检查与实拍 | 推荐 Unreal Engine 5.5，也可适配其他引擎 | 不需要 |
| 补视图、生成底模或细节法线 | 可选用已授权的图像或 3D 生成工具 | 在线生成需账号、接口或已登录的工具，可能计费 |

**技能本身不请求网络，也不要求填写 API 密钥。** AI 客户端自己的联网方式与费用由客户端决定。只有本地工具链和 AI 都能离线运行时，整个流程才能离线完成。

公开版是给 AI 阅读和执行的工作说明。技能包只含 Markdown，仓库另附原创示例图片。两者均不附带可执行脚本、模型、源贴图、引擎工程、账号或预设。批处理由 AI 结合本机授权工具实现。没有工具权限时，AI 应提供可操作的步骤，并列出尚未执行的检查。

**提供素材前先核对数据边界。** 把图片附到云端 AI 对话时，文件可能就已离开本机。如果素材不能外传，请在经批准的离线环境中使用，或只提供抽象尺寸和文字描述。

## 快速开始

1. 下载 [v1.0.0 纯文档包](https://github.com/Hongs7/ai-prop-pipeline/releases/tag/v1.0.0)，解压并保留 `ai-prop-pipeline` 文件夹。也可从仓库根目录取四份 Markdown 文件，示例图片无需安装。
2. 支持本地 Skill 的客户端可将该文件夹放入自己的技能目录。其他 AI 可直接读取 [SKILL.md](SKILL.md)、[制作指南](PRODUCTION.md) 和 [验收指南](REVIEW.md)。
3. 提供你有权使用的参考图或模型，说明用途、目标平台、尺寸和输出要求。先让 AI 检查环境，试做一件，再决定是否批量处理。

### 可直接给 AI 的任务

> 使用 ai-prop-pipeline，先检查本机软件、版本和权限。用我提供的原画试做一件道具，正面朝本地 +X，保留轮廓、把手净空和接触点。给出两档三角面预算，比较游戏视距下的差异。先在独立目录验证，不上传素材，不覆盖现有资产。能使用引擎时给我原画和实拍对照，缺少工具时说明哪些步骤还没验证。

## 一件道具怎样走完流程

| 阶段 | 实际产出 |
| --- | --- |
| 盘点与量测 | 输入清单、款式对应关系、可见结构与推定部位 |
| 建模与优化 | 量测建模、高模简化或生成底模，比较候选面数和轮廓 |
| UV 与材质 | 检查接缝与投射，按需把浅纹理合入切线法线 |
| 导出与复验 | 重开 FBX，复测尺寸、正面、原点、材质和碰撞 |
| 引擎落地 | 在副本试导，检查同款替换、新款另存、原摆位和回退点 |
| 验收与迭代 | 等比例对照、局部问题记录、同机位复拍与版本复查 |

## 换一台电脑或换一个 AI

推荐版本是适配起点。让 AI 先识别可用工具，再把任务映射到本机软件、坐标系、单位、材质通道及导出器。用临时基础几何体完成一次导出、导入和回读。未验证的组合要明确标记。完整的适配步骤见 [SKILL.md](SKILL.md)。

生产输入、临时脚本、检查报告和导出物都保存在使用者本地的独立工作目录。分享技能时只分享经审阅的通用文档。
