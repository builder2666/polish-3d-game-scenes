# 在真实项目里执行

先检查进入场景的实际入口、版本、渲染路径和目标平台，再从下面选对应段落。字段、单位和支持情况以项目锁定的版本和官方文档为准。用可保存、可重跑的方式，优先更新局部实例或覆盖。

## 选改动和调节范围

- **过平或高光过油**：先保持相机和曝光，将疑似冲淡主光的那一盏补光暂时减半或关闭作为诊断对照；恢复后看需回调多少暗部细节。灰材质对照可分离布光和贴图；中性环境或代表性的反射源对照可分离材质和反射路径。
- **材质像一个模子**：先查颜色贴图和数据贴图是否被正确解读；颜色输入通常按 sRGB 解码，数据输入按线性数据读，导入器已处理时不重复转换。打包图按格式与 shader 核对各通道，区分 roughness 和 smoothness；遇到凹凸反转，先查切线空间和法线 Y 方向（OpenGL / DirectX 约定），用斜光和已知凹凸方向验证。再挑一个代表物件，在当前灯光下对照不同粗糙度或微表面尺度。金属度工作流里，裸露导体与漆膜、木材等电介质按各自物性设置；通过合适的反射环境验证。程序噪声用于可解释的纹理变化，不在所有物件上加同种颗粒。
- **悬浮、阴影糙、透视分不开**：先核对几何接触、投射/接收、覆盖和偏移；AO 或接触阴影只负责旧路径漏掉的小范围细节。做雾的对照时从低强度开始，以可见地标的实际距离和玩法识别距离定范围，体积效果仅在需要真实光束且预算允许时使用。
- **高光剪裁、灰雾或泛光**：先关 Bloom 做对照，再隔离光源、曝光与色调映射，保持非测试项不变。恢复 Bloom 时，以有意发光体和应保持干净的相邻表面为两端参照。只有实现明确在场景线性 HDR 中取样、且 1.0 有可比的亮度含义时，才把 1.0 当作阈值试点；曝光位置、色彩空间或软阈值不同就按当前实现测。明亮受光面和反射也可能超过 1.0，必要时用发光遮罩或选择性泛光（若支持）。色调映射变体仅在确认是当前变换导致的问题时试用。将临时诊断覆盖清除再交付。

## Unreal Engine

找当前关卡及流送子关卡、实际摄像机、灯光、Post Process Volume 的优先级和覆盖项、材质实例、Device Profile 及 Scalability。用 Lit、Unlit、Buffer Visualization 分离表面与光照；怀疑进出室内外亮度抽动时，先固定曝光做对照，再校准项目允许的 Eye Adaptation 范围。检查已有 Skylight、反射捕捉和烘焙，别假定移动端支持桌面的 Lumen 或 VSM。用目标档进入 PIE / Standalone 或可用的目标构建；有条件用 `stat unit` 和匹配平台的 GPU profiler。编辑器视口不能当真机证据。

**高频核对项**：[Auto Exposure](https://dev.epicgames.com/documentation/en-us/unreal-engine/auto-exposure-in-unreal-engine) 的 `Min EV100` / `Max EV100` 在启用相应亮度范围的版本中取相同值可锁定自动曝光；旧配置可能显示 `Min Brightness` / `Max Brightness`。留意相机覆盖以及编辑器曝光覆盖。

## Unity

确认 Built-in、URP 或 HDRP，查 Quality 档绑定的渲染资产、相机、Volume、Reflection Probe、贴图导入和烘焙。按实际 Shader 的通道约定读 smoothness / roughness；不要跨管线照搬。接触细节问题可查当前 URP Renderer Feature 是否有 SSAO，反射缺失优先核对探针覆盖；检查版本和管线后再选探针系统（例如项目已支持的 APV）或补烘焙。用 Game View 或 Player 的实际质量档，必要时重烘焙；用 Frame Debugger / Profiler 定位，再以目标构建验证。

**高频核对项**：`Project Settings > Player > Other Settings > Rendering > Color Space` 核对 `Gamma` / `Linear` 和目标平台支持；如果怀疑运行时与配置不符，查 `QualitySettings.activeColorSpace`。贴图导入核对 `sRGB (Color Texture)` 与 `Texture Type: Normal map`。只在证据指向颜色计算且平台支持时做 Linear 对照；这是项目级改动，需回查旧素材、定制 shader、烘焙和后期。

## Godot

查 `project.godot` 的渲染方法、目标平台及关卡的 WorldEnvironment、Camera3D 覆盖、Light3D、材质和 ReflectionProbe。核对当前方法是否支持 SSAO、体积雾或现有 GI；在支持受限的平台，先看当前版本可用的光照烘焙、探针和轻量方案。共享资源用副本或对象覆盖；运行实际导出路径，确认环境和烘焙资源已加载，再用 Profiler / Monitors 核对。

**高频核对项**：Godot 4 的 [`Environment`](https://docs.godotengine.org/en/stable/classes/class_environment.html) 资源可查 `tonemap_mode`、`ambient_light_source` 和 `reflected_light_source`；先确认实机生效的是 WorldEnvironment 资源还是 Camera3D 的 `environment` 覆盖。

## Three.js / React Three Fiber 与 Babylon.js

查锁文件、Canvas/engine 初始化、活动相机、实际后端（WebGL/WebGPU）、渲染缓冲尺寸和后处理。Three.js / R3F 先核对材质色彩空间、环境映射与投影链：渲染器、灯以及网格各自的阴影设置，覆盖范围按玩法区收紧。用合成器时检查输出和色调变换在整条链只做一次。R3F 同时查 JSX 里的 Canvas、环境组件和后处理覆盖。Babylon.js 查 scene 的 image processing、environment texture、材质和 ShadowGenerator 的 caster/receiver 路径，以及相机绑定的后处理是否覆盖场景设置。启动实际网页，按交付视口和设备像素比抓前后图；测默认交互、同路线帧时间和渲染器统计。

- **Three.js / R3F**：支持 `Texture.colorSpace` 的版本，sRGB 编码的 base color / emissive 图设为 `SRGBColorSpace`；roughness / normal / metalness / AO 数据图用 `NoColorSpace`；HDR 环境图依编码处理，不照搬底色设置。看过实际输出后，再决定是否在该管线对比 `ACESFilmicToneMapping`。斜面自阴影有条纹时微调 `light.shadow.normalBias`，并看是否引入离地或漏光。
- **Babylon.js**：前置核对 `scene.environmentTexture`、`scene.imageProcessingConfiguration`，再查 `ShadowGenerator.addShadowCaster(mesh)` 和 `mesh.receiveShadows`；调 `normalBias` 后回看物体脚下是否仍贴地。

## Blender / 离线资产

看 Cycles 或 EEVEE、单位、活动相机、节点输入、灯光、显示变换和合成器。用当前灯光看不同材料的高光响应，确认适合再加 Detail Normal / Bump；用区域灯按场景里可见光源定方向和尺寸。视图变换先沿用项目既有设置，只有确需修高光滚降或显示响应时再比较支持的选项。通过现有 Blender 或可保存的脚本修改，留可编辑文件，用确定的相机和帧实际渲染。导出 glTF 等格式时复查目标格式可保存的属性；复杂节点或 Blender 特效不等于已导出。目标是游戏时还要进对应引擎验证。

**高频核对项**：Blender 4.x 的 `Color Management > View Transform`（脚本 `scene.view_settings.view_transform`）中，若 `Standard` 下高光失去层次，固定灯光和曝光对比 `AgX`，检查亮部及美术色板一起变化了多少。数据图在图像的 `Color Space`（`image.colorspace_settings.name`）查 `Non-Color`。

## 留证据

调整后的停用对照不是最终配置。几项必须同时生效时视为一个改动组，若要归因到单独因素，留只改这一项的变体。对照记下版本、相机、帧或路线、画幅和有意改变的变量。灯数、透明与粒子、阴影距离、贴图分辨率或后处理变动时，尽量用目标设备、同质量档和同路线测帧时间及慢帧。只做了配置检查、离线渲染或替代样例时，交代实际证据覆盖的范围。
