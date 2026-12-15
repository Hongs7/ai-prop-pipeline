# 地下储物间 · 黄昏

[返回首页](../../README.md)　·　[写实近景预设](../../presets/realistic-closeup.md)　·　[按步骤复验](../../presets/closeup-tests.md)

[![地下储物间，黄昏斜光中的货架和吉他](dusk-4k.jpg)](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/dusk-4k.png)

**首版黄昏 · 4K 重渲**　/　Blender Cycles

沿用[首版原图](dusk.jpg)的模型、贴图、18 盏灯和相机。将 1,264 × 711 的预览重渲到 3,840 × 2,160，每像素采样上限从 21 提高到 336。点击上图可查看无损 PNG，建议在原尺寸下看漆罐提梁、叶缘和档案盒纸纹。

下面的网格图、白模与 UE 实拍使用后续修订版。主相机和场景总面数保持一致，部分钢架、木板的细节有更新，顶层一只档案盒转了 180°。

## 三角面分布

[![实物三角面布线与六类道具开销](triangle-budget-4k.jpg)](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/triangle-budget-4k.png)

面数从导出的三角网格回读，按每次摆放累加。线框图用颜色标注下表的六类物件，底部色条长度表示面数占比。叶片和刷毛的线框保留透明区域里的面片边界。统计包括室内围护、遮挡部分及镜头外的几何，未计入图例、灯光和两种备用网格。

| 类别 | 网格种数 | 摆放次数 | LOD0 三角面 | 占比 |
| --- | ---: | ---: | ---: | ---: |
| 涂料和工具 | 19 | 24 | 46,556 | 31.7% |
| 收纳和纸品 | 16 | 24 | 31,332 | 21.3% |
| 空间、家具和管线 | 8 | 8 | 23,296 | 15.8% |
| 布料和皮具 | 5 | 5 | 21,918 | 14.9% |
| 乐器和球类 | 3 | 3 | 16,112 | 11.0% |
| 花盆和植物 | 4 | 5 | 7,862 | 5.3% |
| **合计** | **55** | **69** | **147,076** | **100%** |

## 白模与细节光照

[![中性材质受光，保留法线和遮罩，4K 渲染](detail-lighting-4k.jpg)](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/detail-lighting-4k.png)

把所有表面换成相同的白色非金属材质，粗糙度固定为 0.49。用侧光检查漆滴、卷边、纸板压纹和缝线。保留法线强度、蕨叶透光和透明遮罩，去掉颜色、金属度及印刷的干扰。

**[关闭法线的同机位白模](clay-geometry-4k.jpg)**　·　[开启法线的 4K 白模](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/detail-lighting-4k.png)　·　[4K 面数图](https://raw.githubusercontent.com/Hongs7/ai-prop-pipeline/main/examples/storeroom/triangle-budget-4k.png)

<details>
<summary>看四处局部受光 · 白模近景</summary>

近景另加窄侧光，观察凹凸在不同角度的变化。

| 漆罐 · 干漆与提梁 | 蕨叶 · 叶轴和叶缘 |
| --- | --- |
| [![漆罐细节](clay-tins.jpg)](clay-tins.jpg) | [![叶缘细节](clay-fern.jpg)](clay-fern.jpg) |
| **皮包 · 滚边和搭扣** | **帽子 · 织纹与接缝** |
| [![皮包细节](clay-satchel.jpg)](clay-satchel.jpg) | [![帽子细节](clay-cap.jpg)](clay-cap.jpg) |

</details>

## 01　把轮廓做进模型

先撤去颜色、印刷和污迹，看侧面与背面能否读出材料的厚度和装配方式。灰模上排为旧版，下排为本版。

[![两版道具的同视角灰模对照](clay.png)](clay.png)

[背面结构](rear.png)　·　[剪影对照](silhouette.png)　·　[漆罐、帽子和木箱布线](wire.jpg)　·　[皮包、折布和喷壶布线](construction.jpg)

皮包的褶边在底部内收，搭盖压在侧片上。折布沿同一片表面回折，下层被压扁。喷头、扳机与锁环各有截面。刷毛则用弯曲毛束搭配四组纤维遮罩，缩减逐根建模的开销。

## 02　分别检查五层材质

[![基础色、粗糙度、环境遮蔽与接触阴影、金属度、DirectX 切线法线](split.png)](channels.png)

[五层并排与着色结果](channels.png)　·　[基础色](base.png)　·　[粗糙度](roughness.png)　·　[AO](ao.png)　·　[金属度](metallic.png)　·　[法线](normal.png)

基础色使用 sRGB。线性 ORM 的红、绿、蓝通道依次存放 AO、粗糙度和金属度。斜切展示图的 AO 格叠加了接触阴影，独立 AO 图只取红通道。漆膜、锈皮与印刷纸按非金属处理，磨穿或露出镀锌层的部分保留金属反射。法线单独使用 DirectX 切线空间。

<details>
<summary>在灰色材质下分辨细节来自几何还是法线　·　Cycles</summary>

| 漆罐 · 关闭法线 | 漆罐 · 启用法线 |
| --- | --- |
| [![漆罐 · 关闭法线](tin-off.jpg)](tin-off.jpg) | [![漆罐 · 启用法线](tin-on.jpg)](tin-on.jpg) |

| 蕨叶 · 关闭法线 | 蕨叶 · 启用法线 |
| --- | --- |
| [![蕨叶 · 关闭法线](leaf-off.jpg)](leaf-off.jpg) | [![蕨叶 · 启用法线](leaf-on.jpg)](leaf-on.jpg) |

</details>

## 03　在引擎中复验

[![最新版本的 UE 中性光全景](ue-scene.png)](ue-scene.png)

**Unreal Engine 5.5.4　/　D3D12 · SM6 · Lumen**

中性光用来查结构、污迹和高光。以下对照每组保持机位与曝光一致。点击任一图片可查看原尺寸。

### 磨损与摆放

| 调整前 · 横梁与木板出现重复纹样 | 调整后 · 按构件分配纹理和磨损 |
| --- | --- |
| [![调整前 · 横梁与木板出现重复纹样](ue-rack-before.png)](ue-rack-before.png) | [![调整后 · 按构件分配纹理和磨损](ue-rack.png)](ue-rack.png) |

横梁沿长度分段，立柱按高度分配受潮区域。锈水从孔眼下方流出，干漆聚集在罐底附近。木箱逐板变化，纸箱错开水线，顶层档案盒转向，减少相同标签并排出现。

<details>
<summary>查看刷毛、朝向和纹理重复检查</summary>

| 刷毛 · 早期结构 | 刷毛 · 弯曲毛束与纤维遮罩 |
| --- | --- |
| [![刷毛 · 早期结构](ue-brush-before.png)](ue-brush-before.png) | [![刷毛 · 弯曲毛束与纤维遮罩](ue-brush.png)](ue-brush.png) |

| 导入初版 · 查看各件正面 | 复验 · 统一局部 +X 向前 |
| --- | --- |
| [![导入初版 · 查看各件正面](ue-axis-before.png)](ue-axis-before.png) | [![复验 · 统一局部 +X 向前](ue-axis-after.png)](ue-axis-after.png) |

导出前将物件正面烘入局部 +X，场景中再按需要设置朝向。检查时将旋转归零，避免摆放角度掩盖资产方向问题。

从十根横梁各取 1,245 × 26 像素的基础色内区，排除同形铆钉和上下边缘。做 45 次两两比较及 70 次指定间距的自相关检查，最大绝对相关系数为 0.127。该值只覆盖这些位置和间距，仍需目检大范围的图案重复。

</details>

### 金属度与法线开关

| 镀锌桶 · 金属度置零 | 镀锌桶 · 恢复金属度 |
| --- | --- |
| [![镀锌桶 · 金属度置零](ue-metal-off.png)](ue-metal-off.png) | [![镀锌桶 · 恢复金属度](ue-metal-on.png)](ue-metal-on.png) |

| 漆罐 · 掠射光，关闭法线 | 漆罐 · 掠射光，启用法线 |
| --- | --- |
| [![漆罐 · 掠射光，关闭法线](ue-tin-off.png)](ue-tin-off.png) | [![漆罐 · 掠射光，启用法线](ue-tin-on.png)](ue-tin-on.png) |

| 蕨叶 · 保留遮罩，关闭法线 | 蕨叶 · 保留遮罩，启用法线 |
| --- | --- |
| [![蕨叶 · 保留遮罩，关闭法线](ue-leaf-off.png)](ue-leaf-off.png) | [![蕨叶 · 保留遮罩，启用法线](ue-leaf-on.png)](ue-leaf-on.png) |

<details>
<summary>如何排除连续两次截图本身的差异</summary>

保留完整材质重复拍摄一次，再只关闭目标参数。表内记录主体区域 RGB 的平均绝对差，按 0 至 255 的显示值计算。数值用于确认参数产生了可见作用，不能用来评价美术质量。

| 目标 | 同设置复拍 | 切换目标参数 |
| --- | ---: | ---: |
| 镀锌桶金属度 | 0.063 | 70.528 |
| 漆罐法线 | 0.695 | 2.115 |
| 蕨叶法线 | 0.749 | 8.268 |

</details>

### 近景实拍

| 吉他 · 琴弦、琴桥与木纹 | 漆罐 · 折边和干漆 |
| --- | --- |
| [![吉他 · 琴弦、琴桥与木纹](ue-guitar.png)](ue-guitar.png) | [![漆罐 · 折边和干漆](ue-paint.png)](ue-paint.png) |

| 皮包 · 带孔与带扣 | 折布 · 织纹和回折 |
| --- | --- |
| [![皮包 · 带孔与带扣](ue-clasp.png)](ue-clasp.png) | [![折布 · 织纹和回折](ue-weave.png)](ue-weave.png) |

| 保温箱 · 锁扣、轴与加强筋 | 纸张 · 弯曲和叠层 |
| --- | --- |
| [![保温箱 · 锁扣、轴与加强筋](ue-ice.png)](ue-ice.png) | [![纸张 · 弯曲和叠层](ue-paper.png)](ue-paper.png) |

| 帽子 · 分片与接缝 | 货架 · 钢梁与托板 |
| --- | --- |
| [![帽子 · 分片与接缝](ue-cap.png)](ue-cap.png) | [![货架 · 钢梁与托板](ue-rack.png)](ue-rack.png) |

## 04　记录几何与材质成本

| 项目 | 实测结果 |
| --- | --- |
| 独立网格 | 57 种，合计 129,298 个三角面。其中 55 种摆放 69 次，另有 2 种备用 |
| 场景 LOD0 | 从 109,130 增至 147,076 个三角面，增加 37,946 个，主要用于轮廓和结构 |
| 顶点 | 独立网格合计 70,416 个几何顶点，UE 中为 154,796 个渲染顶点 |
| 材质段 | 独立网格共 216 段，按摆放合计 257 段。实际绘制调用需在目标平台测量 |
| 道具材质 | 86 个材质实例，100 张独立纹理，源文件约 158.6 MiB。显存占用需另测 |

| 代表物件 | 旧版三角面 | 本版三角面 |
| --- | ---: | ---: |
| 皮包 | 1,324 | 8,224 |
| 单件折布 | 1,344 | 3,338 |
| 保温箱 | 2,684 | 5,142 |
| 喷壶 | 1,412 | 3,348 |
| 帽子 | 3,622 | 5,542 |
| 扫帚 | 3,816 | 2,612 |

在空白 Blender 进程中重读 FBX，再用 UE 重新加载、核对三角面与材质槽。修复钢架倒角的零面积 UV 和保温箱搭扣窄边丢面后，57 个网格的三角面数一致，未检出零面积面、零面积 UV 或无效切线。材质抽查覆盖 14 个代表材质、19 个已知金属或非金属位置。

单视角看不到的内部、背面和实际尺寸由建模推定。尚未验收目标平台的碰撞、纹理流送、LOD 切换和帧率。

## 制作与来源

这套独立演示使用 Blender 4.3.2 与 Unreal Engine 5.5.4。模型、道具印刷、植物图集和程序纹理为演示制作。本例通过截面建模、遮罩和切线法线补足细节，未调用在线建模或贴图生成服务。示例图片只在仓库展示，技能包仅含工作说明。

部分材质使用 [Poly Haven 的 CC0 贴图](https://polyhaven.com/license)。

[concrete_wall_008](https://polyhaven.com/a/concrete_wall_008) · [dirty_concrete](https://polyhaven.com/a/dirty_concrete) · [forest_floor](https://polyhaven.com/a/forest_floor) · [garage_floor](https://polyhaven.com/a/garage_floor) · [plastered_wall](https://polyhaven.com/a/plastered_wall) · [plywood](https://polyhaven.com/a/plywood) · [rough_wood](https://polyhaven.com/a/rough_wood) · [rusty_metal_02](https://polyhaven.com/a/rusty_metal_02) · [wood_table_001](https://polyhaven.com/a/wood_table_001)

[查看另一种预设的 Cove 家具案例](../cove/README.md)　·　[下载技能包](https://github.com/Hongs7/ai-prop-pipeline/releases/download/v1.2.0/ai-prop-pipeline-v1.2.0.zip)
