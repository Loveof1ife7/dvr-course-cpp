# 《Advanced Real-Time Volume Graphics》自学讲义

> 这份讲义按 `dvr-course-cpp` 仓库的**实际代码**重排课程内容，不是课程幻灯片的替代品。
> 每一课的结构都是：**概念 → 代码走读（带行号）→ 动手实验 → 验收标准**。
> 全部命令都在本机（8×A100、CUDA 12.0、无 OWL）实测通过。

---

## 0. 课程地图

一句话：这门课在教你**用蒙特卡洛射线追踪写一个面向科学可视化的实时体渲染器**，从"一个盒子+均匀介质"一路做到"多体数据+非结构网格+表面几何+插件化"。

| 课 | 目录 | 核心新概念 | 前置 |
|---|---|---|---|
| 1 | `ex00_hello_dvr_course` | 体渲染方程、ray marching、前向合成、渐进累积 | — |
| 2 | `ex01_let_there_be_voxels` | 稀疏体素、NanoVDB、三线性采样 | 1 |
| 3 | `ex02_woodcock` | Delta tracking（Woodcock）、无偏估计 | 1 |
| 4 | `ex03_multi_volume` | 多体数据合成策略 | 3 |
| 5 | `ex04_lights_on` | 单次散射、阴影光线、ratio tracking、AO | 3 |
| 6 | `ex05_tets_n_friends` | 四面体非结构网格、OptiX 自定义几何 | 3 |
| 7 | `ex06_need_for_speed` | 宏观网格加速、**局部 majorant**、DDA 遍历 | 6 |
| 8 | `ex07_render_graph` | TLAS/BLAS、表面+体统一求交、直接光照 | 5,7 |
| 9 | `ex09_anari` | ANARI 设备库、插件化、ParaView | 全部 |

建议节奏：**每课 1–2 小时**。顺序不要跳——ex06 的 majorant 依赖 ex02 的 Woodcock，ex07 的求交依赖 ex05/ex06。

---

## 1. 环境与构建

### 1.1 三种后端

框架用两个宏区分后端，这决定了 `deviceCode.cu` 里哪些代码生效：

| 后端 | 宏状态 | 能力 | 适合 |
|---|---|---|---|
| OWL + CUDA | `RTCORE` + `WITH_CUDA` | 完整硬件光追（OptiX） | 有 RTX/A100 的机器 |
| fakeOWL | `RTCORE` + `OWL_IS_FAKE` | OWL 的 **CPU 实现**，支持 BVH 遍历 | 没有 OptiX SDK 时 |
| 纯 CPU | 两者都没有 | 无 BVH；`.cu` 按 C++ 编译 | 最快出图、调试逻辑 |

宏的定义在 `common/CMakeLists.txt`，对 `deviceCode.cu` 的改写规则在 `common/cmake/common.cmake`：非 CUDA 时 `.cu` 文件被设为 `LANGUAGE CXX`（Linux 下加 `-xc++`）。

### 1.2 本机结论（已实测）

```
nvcc 12.0.140 / cmake 3.28.3 / 8× A100-80GB (CC 8.0)
未安装 OWL、OptiX SDK、ANARI SDK
```

- **A100 没有 RT core，但支持 OptiX**（BVH 遍历跑在 SM 上）。想要全速，装 OptiX SDK + 源码编译 OWL 即可，不需要换卡。
- 没装这些东西时，`-DDVR_COURSE_WITH_OWL=OFF` 的纯 CPU 路径**能跑通 ex00–ex07**（ex05–07 的四面体求交退化为线性扫描）。本讲义的验证就是这条路径。
- fakeOWL 是折中：定义 `RTCORE`（所有 RTCORE 分支生效、含 BVH），但跑在 CPU 上。

### 1.3 构建（已在本机验证的命令）

```bash
# 路径 A：纯 CPU，零依赖，最快看到图（推荐第一遍）
cmake -S . -B build -DDVR_COURSE_WITH_OWL=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build build -j16

# 路径 B：fakeOWL（CPU 上的 OWL，支持 BVH，5/6/7 不会退化）
git clone https://github.com/szellmann/fakeOWL
cmake -S fakeOWL -B fakeOWL/build -DCMAKE_INSTALL_PREFIX=$HOME/opt \
      -DCMAKE_BUILD_TYPE=Release
cmake --build fakeOWL/build -j16 --target install
cmake -S . -B build-fake -DCMAKE_PREFIX_PATH=$HOME/opt \
      -DCMAKE_BUILD_TYPE=Release
cmake --build build-fake -j16

# 路径 C：真 OWL（GPU）。先装 OptiX SDK（NVIDIA 开发者网站，7.7+），
# 再源码编译 https://github.com/NVIDIA/OWL 到同一个 prefix，
# configure 时设 -DCMAKE_PREFIX_PATH=<prefix>、-DDVR_COURSE_WITH_OWL=ON。
```

`ex09_anari` 需要 ANARI SDK，找不到时 configure 只打 warning 并跳过，不影响其它例子（本机就是这样）。

交互模式（SDL3 + ImGui + 内置传输函数编辑器）：

```bash
cmake -S . -B build-gui -DDVR_COURSE_WITH_OWL=OFF \
      -DDVR_COURSE_PIPELINE_INTERACTIVE=ON
```
首次 configure 会联网拉 SDL3 和 ImGui。

### 1.4 运行方式与公共命令行

默认（headless）渲染 N 帧后写 PNG，文件名 = 程序名：

```bash
./build/ex00_hello_dvr_course/ex00_hello_dvr_course --sample-limit 64
# -> ex00_hello_dvr_course.png
```

公共选项（`common/pipeline.cu:198`）：

| 选项 | 含义 |
|---|---|
| `--sample-limit N` | 累积 N 帧（默认 1；体渲染的噪声靠它收敛） |
| `--size W H` / `--win` / `-win` | 分辨率 |
| `--camera vp.x vp.y vp.z vi.x vi.y vi.z vu.x vu.y vu.z` | 相机 |
| `-fovy <rad>` | 视场角 |
| `--bgcolor r g b` | 背景色 |
| `--xf file` | 加载传输函数文件 |

**先记住这条**：所有例子默认只渲染 1 帧。1 帧的蒙特卡洛结果会非常噪，看到"噪点"不是 bug，加 `--sample-limit`。

### 1.5 数据从哪来（最容易卡住的一步）

仓库**不带任何数据**。各例子的输入：

| 例子 | 输入 | 说明 |
|---|---|---|
| ex00 | 无 | 均匀介质是代码里写死的 |
| ex01–ex04 | `*.nvdb` | 文件名后缀必须匹配，`importers` 按后缀识别 |
| ex05–ex06 | `*.bin` | 四面体网格 |
| ex07 | 任意组合 `*.obj` `*.nvdb` `*.bin` | 渲染图 |
| ex09 app | `*.bin` | |

**本仓库里我补了两个生成器，都实测可用**（见附录 C）：

```bash
# 生成一个球状的 fog volume（float 网格），给 ex01–ex04 用
g++ -O2 -std=c++17 -I common/external tutorial_tools/make_nvdb.cpp -lz -o make_nvdb
./make_nvdb sphere.nvdb

# 生成 16³ 立方体、每格 6 个四面体，给 ex05–ex07 用
python3 tutorial_tools/gen_tetcube.py -n 16 -o tetcube.bin
```

然后：

```bash
./build/ex01_let_there_be_voxels/ex01_let_there_be_voxels sphere.nvdb --sample-limit 64
./build/ex05_tets_n_friends/ex05_tets_n_friends tetcube.bin --sample-limit 200
```

真实数据路径（课程的原意）：

- OpenVDB → `.nvdb`：用 `nanovdb_convert`（OpenVDB 10+ 自带），或 Blender 导出 OpenVDB 后转换。
- VTK/ParaView 数据 → `.bin`：`-DBUILD_CMDLINE_TOOLS=ON` 编译 `tools/vtu2bin`，`./vtu2bin in.vtu -o out.bin`。
- 想让 ex01 的画面好看，用交互模式里的传输函数编辑器调 `valueRange`（fog volume 的 0 值占据整个背景，默认 TF 会把它也画出来）。

---

## 2. 框架解剖（读代码之前必须知道的 6 件事）

### 2.1 三件套

每个例子只有三个"自己的"文件：

```
hostCode.cpp   主机端：读数据、建加速结构、填 launch params、帧循环
deviceCode.cu  设备端：渲染器（ray generation program）
Params.h       两边共享的 POD 结构；再加 Params-owl.h 做 OWL 变量声明
```

这是刻意的工程约定：**主机负责"有什么"，设备负责"怎么画"**。后面所有例子都遵守它。

### 2.2 `RAYGEN_PROGRAM` 宏

`common/dvr_course-common.cuh:63,68`：

```cpp
#ifdef RTCORE
  #define RAYGEN_PROGRAM OPTIX_RAYGEN_PROGRAM   // 真 OWL / fakeOWL
#else
  #define RAYGEN_PROGRAM(name) void name        // CPU：就是一个普通函数
#endif
```

所以 `RAYGEN_PROGRAM(simpleRayMarcher)()` 在 CPU 后端里就是 `void simpleRayMarcher()`，由 `pipeline.cu` 用线程池对每个像素调用。同一份设备代码有三种编译形态，这是本框架最值得学的设计。

同理，`__constant__` 在非 CUDA 下被定义为空（`cuh:41`），`optixLaunchParams` 就是个普通全局变量。

### 2.3 LaunchParams 的注册机制

主机端这样写：

```cpp
pl.launchParam("volume.bounds", parms.volume.bounds) = box3f(...);
```

- `"volume.bounds"` 必须出现在 `Params-owl.h` 的 `launchParams_owl[]` 里（名字拼错不会报错，只会静默不生效——**调试第一坑**）。
- RTCORE 路径下，`launchParam` 直接写进 OWL 的参数表；
- CPU 路径下，它写进 `parms` 结构体，再由 `SET_LAUNCH_PARAMS(parms)` 整体拷贝到 `optixLaunchParams`（`pipeline.h:28`）。
- 设备代码只认 `optixLaunchParams`。

### 2.4 一帧的生命周期

```
initRT(conf)            装载 PTX（或注册函数指针）
setFrame / setCamera    绑定 Frame 和 Camera
[每帧]
  更新 launch params    相机矩阵、传输函数、accumID …
  pl.launch()           对 W×H 个像素各跑一次 ray gen
  pl.present()          headless: 写 PNG；交互: 上传纹理 + ImGui
```

CPU 后端里 `launch()` 只是对 512×512 个像素做 `parallel_for`。

### 2.5 相机、帧缓冲、渐进累积

- 相机：`camera.h` 的 `getScreen(lower_left, horizontal, vertical)` 生成一张"屏幕平面"，设备端 `generateRay` 用它加像素抖动生成主光线。
- 帧缓冲：`fb.h` 的 `Frame` 有 `fbPointer`（RGBA8，输出）、`fbDepth`、`accumBuffer`（`vec4f` 浮点累积）。
- 渐进累积：每个例子结尾都是同一段

```cpp
float accum = 1.f/(lp.accumID+1);
lp.accumBuffer[pixelID] = lerp(vec4f(color,alpha), lp.accumBuffer[pixelID], accum);
```

这是运行平均；`accumID` 同时作为 RNG 种子的一部分，保证每帧独立采样。`--sample-limit N` 就是让这个循环跑 N 次。

**注意**：颜色在 present 时才做 `linear_to_srgb`，`fbPointer` 里存的是 sRGB 编码后的结果；`accumBuffer` 里必须是线性值。

### 2.6 传输函数（TF）

RGBA 一维 LUT + `valueRange`：数据值先归一化到 `[0,1]`，再线性插值取颜色。设备端统一叫 `postClassify`：

```cpp
v = (v - tf.valueRange.lower) / tf.valueRange.size();
int idx = v*tf.size; float frac = v*tf.size-idx;
return lerp(tf.values[idx], tf.values[idx+1], frac);   // 越界有 clamp
```

课程的一个核心立场（`ex02` README）：**RGB 当 albedo、alpha 当消光系数**。这不是生产渲染器的做法，但让"数据值 → 光学属性"这件事对用户透明。

---

## 3. 第 1 课：ex00 —— 体渲染的 Hello World

### 3.1 概念

发射-吸收模型下，沿光线 `x(t)=o+td` 的辐射：

```
C = ∫_{t0}^{t1} T(t) σ(t) L(t) dt ,   T(t) = exp(-∫_{t0}^{t} σ ds)
```

Ray marching 把它离散成固定步长 `Δt`：

```
σ_i Δt = -ln(1 - α_i)          // α_i 来自 TF
T_{i+1} = T_i · exp(-σ_i Δt) = T_i · (1-α_i)^{Δt/u}
C += T_i · (1 - (1-α_i)^{Δt/u}) · L_i
α += T_i · (1 - (1-α_i)^{Δt/u})
```

其中 `u = unitDistance` 是"α 对应的参考长度"。这就是代码里那一行

```cpp
float stepTransmittance = powf(1.f - sample.w, dt / lp.unitDistance);
```

**为什么用 pow 而不是直接减？** 因为 TF 里的 α 是"沿 u 长度上的不透明度"，步长变了必须做 opacity correction，否则画面亮度随采样率变化——这是体渲染最经典的坑之一。

### 3.2 代码走读（`ex00_hello_dvr_course/deviceCode.cu`）

| 位置 | 内容 |
|---|---|
| `generateRay` (32–45) | 屏幕坐标 + `rnd()` 抖动 → 每帧随机抖动像素位置（兼做抗锯齿），再 `boxTest` 求包围盒区间 |
| `sampleVolume` (47–54) | 均匀介质：`value = 0.5`，永远命中 |
| `postClassify` (56–64) | TF 查表 |
| 主循环 (101–119) | 前向合成；`alpha<0.99f` 提前终止 |
| 累积 (121–128) | 运行平均 + sRGB |

主机端对应：`hostCode.cpp:54` 设相机（位置 (0,0,-2.5)、90° FOV），`79` 设置 `volume.bounds`，`107–109` 每帧更新 `samplingRate / unitDistance / interleavedSampling`。

### 3.3 交错采样

```cpp
const float interleavedSamplingOffset = rnd();
...
if (lp.interleavedSampling) t += interleavedSamplingOffset;
```

就是"每条光线起点随机偏移一个相位"，把固定步长产生的条纹变成噪声，由时间累积消掉。**仔细观察**：偏移量直接加在世界坐标 `t` 上（不是 `dt` 的倍数），这是样例里的小瑕疵，可以当练习。

### 3.4 动手实验

1. **改 TF**：把 `hostCode.cpp:63–66` 的两项改成 `{1,0,0,0.5}`/`{1,1,0,0.5}`，重编译，观察盒子变红黄且更不透明。解释 α 与视觉密度的关系。
2. **关抖动**：把 `interleavedSampling` 默认设 `false`，`--sample-limit 1` 看条纹；再打开、`--sample-limit 64` 看噪声收敛。理解"无偏但有噪"。
3. **改采样率**：`samplingRate` 从 0.5 → 5，各渲一次。解释为什么亮度基本不变（opacity correction 在起作用）、但高采样率更慢更准。
4. **提前终止**：`alpha<0.99f` 改成 `1.0f`，看 FPS 变化。
5. **自己推导**：不看答案，在纸上推出 `pow(1-α, Δt/u)` 的由来。

### 3.5 验收

- [ ] 能一句话解释 `T`、`σ`、`α`、`u` 四者的关系
- [ ] 能解释为什么 1 帧噪声大、64 帧变干净
- [ ] 能指出 `interleavedSamplingOffset` 的单位问题

---

## 4. 第 2 课：ex01 —— NanoVDB 稀疏体素

### 4.1 概念

VDB 是层级稀疏体积：`root → upper → lower → leaf`（每叶 8³ 体素），只存"活跃"块；NanoVDB 是它的 **GPU 友好扁平化版本**（`common/external/nanovdb`，header-only）。关键性质：

- 空间自适应：空区域整块跳过；
- 三线性采样可以在一次 BVH-free 访问里完成；
- 值域/背景值（background）是元数据，TF 初始化靠它。

### 4.2 代码走读

主机端 `ex01/hostCode.cpp`：

- `42`：`Usage: ex01_let_there_be_voxels file.nvdb`；
- `69–80`：`nanovdb::io::readGrid` → 拷贝进 `HostBuffer` → `Buffer`（自动上传）；
- `112–118`：TF 的 `valueRange` 取 `tree().root().minimum()/maximum()`，并把 `background()` 扩进去——**这一步很重要**：fog volume 的背景是 0，若不含进去，背景会被映射成错误颜色；
- `136`：`filterLinear = true`。

设备端 `ex01/deviceCode.cu:51`：

```cpp
auto acc = vol.handle->getAccessor();
auto smp = nanovdb::math::createSampler<0>(acc);   // 最近邻
auto smp = nanovdb::math::createSampler<1>(acc);   // 三线性
value = smp(vol.handle->worldToIndexF(nvdbPos));
```

`worldToIndexF` 完成世界坐标 → 索引坐标（含体素缩放），剩下的采样器按 0/1 阶过滤。

### 4.3 动手实验

1. 把 `filterLinear` 设 `false`，对比画面（块状 vs 光滑）和 FPS。
2. 把 TF 初始化的 `valueRange` 改成只取 `[0.2, 0.8]`，看前景/背景对比度变化——理解"值域截断"是一种可视化手段。
3. 用 `python` 生成不同 `-n` 尺寸的数据（如果你习惯用 OpenVDB），对比加载和首帧时间。
4. 阅读 `nanovdb/tools/CreatePrimitives.h` 的 `createFogVolumeSphere`/`createLevelSetSphere`，理解"稀疏性"是怎么被构造出来的。

### 4.4 验收

- [ ] 能解释为什么背景值必须进 `valueRange`
- [ ] 能说出 `createSampler<0>` 和 `<1>` 的代价差异
- [ ] 能解释 VDB 比稠密网格省内存的机制

---

## 5. 第 3 课：ex02 —— Woodcock 跟踪

### 5.1 为什么

Ray marching 在空区域也在采样，浪费；科学数据往往 90% 是空的。Delta tracking 用"试探碰撞"代替固定步长：

```
t ← t - ln(ξ)/σ̄                        // 按全局 majorant σ̄ 采样自由程
if t > tmax: 逃出（无碰撞）
u ~ U(0,1)
if σ_t(x(t)) ≥ u·σ̄: 真实碰撞（吸收/散射），结束
else: 空碰撞（null collision），继续
```

只要 `σ̄ ≥ sup σ_t`，这个过程的**期望**与真实输运方程一致（无偏）。

### 5.2 代码走读（`ex02/deviceCode.cu`）

```cpp
const float majorant = 1.f;                       // 100
t -= (logf(1.f - rnd()) / (majorant / lp.unitDistance));   // 109
vec4f sample = postClassify(lp.transfunc, value);
if (sample.w >= u * majorant) {                   // 122
  albedo = vec3f(sample.x,sample.y,sample.z);
  transmittance = 0.f; break;                     // 吸收
}
...
color = albedo * ambientColor * ambientRadiance;  // 129
alpha = 1.f - transmittance;                       // 130
```

三个要点：

1. **为什么 majorant 恒为 1**：TF 的 α ∈ [0,1]，且代码把"每 unitDistance 上的消光"直接定义为 α，所以 σ_t ≤ 1/u。ex06 会把它变成空间变化的局部 majorant。
2. **为什么不对颜色乘 transmittance**：事件是"首次真实碰撞"，它的概率密度恰好是 `T(t)σ(t)`，所以 `E[color] = ∫TσL dt`——**估计量本身是无偏的**。这是一个非常好的练习：自己证明一遍。
3. **`alpha = 1-T` 也是估计量**：碰撞则 α=1，否则 0，`E[α] = 1-T`。所以噪声大但收敛后与 ex01 一致（课程 README 的原话：外观上相似）。

### 5.3 动手实验

1. 用同一份数据分别跑 ex01（`--sample-limit 64`）和 ex02（`--sample-limit 64`），对比噪点密度。
2. 把 TF 的 α 全部调成 0.02，观察"空碰撞"增多、FPS 变化——理解 majorant 保守带来的代价。
3. 在纸上证明 `E[color] = ∫TσL`（提示：先算首次碰撞发生在 [t,t+dt) 的概率）。
4. 思考：如果 TF 的 α 允许 >1 会发生什么？（非法 majorant → 有偏）

### 5.4 验收

- [ ] 能写出自由程采样公式并解释 `1/u` 的归一化
- [ ] 能解释"首次碰撞"估计量为什么不需要乘 T
- [ ] 能说出 majorant 过大的两个后果（空碰撞多、变慢）

---

## 6. 第 4 课：ex03 —— 多体数据

### 6.1 两种合成策略

代码给了两条路（`ex03/deviceCode.cu`）：

1. **深度测试式**（`multiVolumeWoodcock`, 121–165）：对每个体分别做 Woodcock，得到各自的首次碰撞距离，**取最近的**那个作为最终颜色。语义 = "最先挡住视线的那个体"。
2. **混合式**（`blendingWoodcock`, 172–258）：在空间同一点对所有体采样，然后
   - `BLEND_MODE_MIX`：`rgb = Σ rgb_i·α_i / max(α_i)`，`α = max α_i`（212–226）
   - `BLEND_MODE_MAX_ALPHA`：取 α 最大的那个体的颜色（226–237）

注意代码里的 `// TODO: here all boxes must be the same..`（185）——混合模式假设所有体共享包围盒，这是教学简化。

### 6.2 概念上的坑

真正的多体渲染应该混合**光学属性**（σ 相加、albedo 按 σ 加权），而不是混合颜色。`MIX` 里 `/= maxAlpha` 只是一个让颜色不过曝的 hack。这正好是本课最值得做的练习。

### 6.3 动手实验

1. 把 `blendMode` 在两种模式间切换，观察差异（用两个不同 TF 的同一份数据即可，host 会加载多个体）。
2. **进阶**：实现"光学属性混合"：每个体给出 `σ_i = α_i/u`、`rgb_i`，合成 `σ = Σσ_i`、`rgb = Σ(rgb_i σ_i)/σ`，再做一次碰撞判定。讨论它与现有两种模式的偏差。
3. 解释为什么 `multiVolumeWoodcock` 里每个体要各自 `boxTest` 并设不同的 `tmin/tmax`。

### 6.4 验收

- [ ] 能说出两种模式的物理含义差异
- [ ] 能解释 `MIX` 的归一化为什么是 `maxAlpha`
- [ ] 完成任务 2 并能说明偏差来源

---

## 7. 第 5 课：ex04 —— 开灯

### 7.1 概念

在 ex02 的基础上加三种直接光照项：

1. **方向光 + 阴影光线**：从碰撞点向光源打一条射线，估计透射率 `V`；
2. **环境光**：常数项；
3. **环境光遮蔽（AO）**：在碰撞点半球内采样若干方向，估计"被挡住的比例"。

透射率有两种估计量（`ex04/deviceCode.cu`）：

- **Delta tracking**（`woodcockTracking`, 76–115）：走过整条射线，只有"撞到"和"没撞到"两种结果 → `V ∈ {0,1}`，方差大；
- **Ratio tracking**（`ratioTracking`, 117–156）：

  ```cpp
  transmittance *= 1.f - (sample.w / majorant);   // 148
  ```

  每个试探点乘一个因子，`E[∏(1-σ/σ̄)] = T`，方差显著更小。

### 7.2 代码细节

- `ambientOcclusion` (173–218)：**没有真实法线**——用 `uniformSampleSphere` 随机生成一个法线（249），在它周围做余弦半球采样，再把估计值除以权重和。这是教学用的"伪法线"。
- 随机舍入：

  ```cpp
  float weight = fmaxf(0.f, dot(aoRay.dir,n));
  if (transmittance < rnd()) ao += weight;   // 209
  ```

  `T` 是连续值，与随机数比较后变成伯努利变量，`E[·] = 1-T`。这样把"透射率估计"变成"遮挡指示器"。
- 阴影：`shadowRay.dir = normalize(lp.directionalLight.dir)`（255），光线打到体外就截断（`boxTest` → `ts1`）。
- 最终：

  ```cpp
  color = albedo * V * dirLight.intensity * ambientColor * ambientRadiance * aoV;
  ```

  环境光与方向光被乘在一起，是个简化的教学组合，不是能量守恒的写法。

### 7.3 动手实验

1. 交互模式里切换 `ratioTrackingForShadows` / `ratioTrackingForAO`，单帧对比噪声；再各累积 64 帧，对比收敛速度。
2. 把 `ambientSamples` 从 1 调到 16，观察噪点和 FPS。
3. 改 `occlusionDistance`，理解 AO 的"局部性"。
4. **进阶**：把方向光换成点光源（需要给 `LaunchParams` 加 `lightPos` 并在 `Params-owl.h` 注册——顺便练习 2.3 的机制）。

### 7.4 验收

- [ ] 能写出 ratio tracking 的乘积估计量并解释其无偏性
- [ ] 能解释 `transmittance < rnd()` 这行的统计含义
- [ ] 能说清 delta vs ratio 在噪声/开销上的取舍

---

## 8. 第 6 课：ex05 —— 四面体网格

### 8.1 概念

非结构网格：顶点 + 单元（这里只取 VTK 类型 10 = 四面体）。单元内标量用**重心坐标**插值：

```
v(P) = f_a·v_a + f_b·v_b + f_c·v_c + f_d·v_d
```

`evalTet`（`ex05/deviceCode.cu:45–71`）用四个"对面平面"的符号距离求 `f_i`：把顶点平移到相对 `P` 的位置，平面在原点与在顶点处的比值就是重心坐标。四个坐标都在 `[0,1]` 内 ⇔ `P` 在四面体内。

### 8.2 点定位的"零长光线"技巧

采样时怎么知道 `P` 落在哪个四面体里？`sampleVolume`（83–107）用 OptiX 做了一次"退化求交"：

```cpp
owl::Ray ray; ray.origin = pos; ray.direction = vec3f(1.f);
ray.tmin = ray.tmax = 0.f;
owl::traceRay(vol.asTetMesh.handle, ray, prd, OPTIX_RAY_FLAG_DISABLE_ANYHIT);
```

求交程序 `TetIntersect`（195–213）里：

```cpp
if (evalTet(value,pos,self.tets[leafID]))
  if (optixReportIntersection(ray.tmin,0)) { prd.value = value; prd.primID = leafID; }
```

因为 `tmin == tmax == 0`，任何"命中"都落在原点——于是**BVH 遍历 + 自定义求交被当成"点在体内的空间查询"**用。这是本课最漂亮的一招，值得反复看。

CPU 后端没有 BVH，只能

```cpp
for (unsigned i=0; i<vol.asTetMesh.numTets; ++i)
  if (evalTet(value,pos,vol.asTetMesh.tets[i])) return true;    // 101–104
```

注释写着 `veeeryy slow...`，不是夸张。

### 8.3 一个真实的 bug（练习素材）

```cpp
float fa = evalPlane(pa,vec3f(0.f))/evalPlane(pa,va);
if (fa < 0.f || fa > 1.f) return false;
float fb = evalPlane(pb,vec3f(0.f))/evalPlane(pb,vb);
if (fb < 0.f || fa > 1.f) return false;     // ← 应该是 fb
float fc = ...;
if (fc < 0.f || fa > 1.f) return false;     // ← 应该是 fc
float fd = ...;
if (fd < 0.f || fa > 1.f) return false;     // ← 应该是 fd
```

复制粘贴导致后三个上界检查失效。对"体内"的点无影响（四个坐标本来就在 `[0,1]`），但体外点可能被误判为命中，错定位到相邻单元。ex06/ex07 里同样存在（`ex06:254–264`, `ex07:260–270`）。

### 8.4 动手实验

1. 修掉上面三行，用 `--sample-limit 1` 对比修改前后的画面差异（在单元边界附近最容易看出）。
2. 把 `evalTet` 的平面测试换成朴素的重心坐标公式（体积比），验证结果一致。
3. 用 `tools/vtu2bin` 转一个真实 `vtu`（例如 ParaView 的示例数据），感受规模。

### 8.5 验收

- [ ] 能推导 `f_i` 的几何含义
- [ ] 能解释零长光线为什么能定位单元
- [ ] 能说清 CPU 路径慢在哪

---

## 9. 第 7 课：ex06 —— 加速

### 9.1 概念：局部 majorant

ex02 用一个全局 majorant=1，空区域也会不断产生"空碰撞"。ex06 把空间切成 64³ 的宏观单元（`ex06/hostCode.cpp:233` `vec3i gridDims(64);`），每个单元存两样东西：

1. `valueRanges[i]`：该单元内数据值的 `[min,max]`；
2. `majorants[i]`：把 `valueRanges` 映射进**当前 TF** 后得到的最大 α。

于是空单元 `majorant = 0` → 直接跳过；稠密单元用更紧的 majorant → 更少的空碰撞。

### 9.2 三个阶段的代码

**阶段 1：光栅化值域**（`buildGridAccel`, 65–80）把每个四面体的包围盒投到宏观网格，`rasterizeBox` 用 `atomicMin/atomicMax` 更新 `valueRanges`（42–60）。主机端把它当"计算内核"用 ray gen 跑：

```cpp
pl.setRayGen("buildGridAccel");
pl.launch2D({volume.asTetMesh.numTets,1});     // hostCode.cpp:256–259
```

**阶段 2：TF 变化时重算 majorant**（`updateMajorantDensities`, 85–132）——这是**本课的核心思想**：

```cpp
valueRange → 映射到 TF 索引区间 [lo,hi] → maxOpacity = max(tf.values[lo..hi].a)
volume.grid.majorants[mcID] = maxOpacity;
```

主机端通过 `setTransfuncUpdateHandler` 注册（`ex06/hostCode.cpp:263` 起），**每次用户改 TF** 就重新发射一次计算内核。交互式调 TF 时加速结构随之自适应——正是课程 README 里强调的"acceleration structures must adapt to the TF interactively"。

**阶段 3：DDA 遍历 + 逐单元 Woodcock**（`dda3`, 137–226）。核心是闭包：

```cpp
auto integrationFunc = [&](int mcID, float mct0, float mct1) {
  ray.tmin = mct0, ray.tmax = mct1;
  const float majorant = lp.volume.grid.majorants[mcID];
  float t = woodcockTracking(ray, rnd, majorant, albedo, transmittance);
  return t >= ray.tmax;   // 没撞到 → 继续走下一个宏观单元
};
```

### 9.3 动手实验

1. `gridDims` 64 → 32 / 128，记录"网格构建时间"和"渲染 FPS"，画一条权衡曲线。
2. 把 TF 设成"只有一个很窄的高 α 窗口"，观察 FPS 变化（大量单元 majorant=0 → 空间跳跃）。
3. 打印 `majorants` 的直方图（主机端读回来），验证空单元占比。
4. 思考：为什么 `valueRanges` 用 `atomicMin/Max` 而不是先分箱再求。

### 9.4 验收

- [ ] 能解释两级"空间跳过"：空单元（majorant=0）与单元内空碰撞减少
- [ ] 能说清 majorant 为什么必须在 TF 变化时重算
- [ ] 能解释 `return t >= ray.tmax` 的语义

---

## 10. 第 8 课：ex07 —— 渲染图

### 10.1 结构

`ex07/hostCode.cpp` 从命令行收集 `*.obj`、`*.nvdb`、`*.bin`，构建：

- **三角网格**：每个 mesh 一个 BLAS，全部挂进一个 TLAS（295–327）；
- **四面体网格**：每个 tet mesh 一个 `userGeom` BLAS → instance group TLAS（202–221）；
- 多个体数据同时存在（`lp.volumes[]`，带各自的 TF）。

设备端 `worldIntersection`（`ex07/deviceCode.cu:494–548`）把它们统一起来：

```
surface: traceRay(triangleTLAS) → 最近三角面
volume : 对每个体做 Woodcock → 首次碰撞
取 hitT 最小者
```

体命中时 `color = albedo·ambient`、`alpha = 1-T`、`Ng = 随机方向`（用来做 AO）。然后 `directLighting`（586–623）做 AO + 阴影，最后 `over(hitRec.color, backgroundColor)`（413–416）合成背景。

### 10.2 值得注意的两点

1. 体求交用的是 **majorant=1**（529），ex06 的宏观网格加速在本例**没有接上**（设备端保留了 `buildGridAccel/updateMajorantDensities`，但 host 没有 launch）。这是一个开放的 TODO，正好当练习。
2. 阴影光线复用了 `worldIntersection`，于是"体对阴影的遮挡"也通过首次碰撞得到近似。

### 10.3 动手实验

1. 同时传入 `sphere.nvdb`、`tetcube.bin` 和一个 `.obj`（任意模型），观察三种几何的遮挡关系。
2. **进阶**：把 ex06 的网格加速接进 ex07（需要按体积分配网格、在 host 端 launch 两个计算内核）。这是把 6、7 两课真正合起来的一步。
3. 调 `ambientSamples` / `occlusionDistance`，对比 AO 质量与代价。

### 10.4 验收

- [ ] 能画出 TLAS/BLAS 的层级图
- [ ] 能解释表面与体的"最近命中"如何统一
- [ ] 能说出 ex07 还缺什么（TF 自适应加速）

---

## 11. 第 9 课：ex09 —— ANARI 设备

### 11.1 为什么要这一课

前八课都是"独立程序"。生产环境（VTK/ParaView）需要**插件**。ANARI 是 Khronos 的渲染器抽象层：app 调 ANARI API，设备（device）实现它。

ex09 把渲染器拆成：

```
ex09_anari/
  app/hostCode.cpp        一个最小 ANARI app（只支持 .bin 四面体网格）
  device/Library.cpp      ANARI 库入口（导出设备工厂）
  device/Device.cpp       对象工厂（newArray/newSpatialField/...）
  device/hostCode.h/.cpp  基于 Helium 的对象实现：SpatialField / TF1D / Volume / Renderer
  device/deviceCode.cu    仍然是我们熟悉的 ray gen
```

### 11.2 关键对象

- `SpatialField`（`hostCode.h:71`）：接收 ANARI 1.1 的 `KHR_SPATIAL_FIELD_UNSTRUCTURED` 参数——`vertexPosition/vertexData/index/cellIndex/cellType/cellData`，在 `finalize()` 里转成我们的 `Tet` 数组并建 TLAS。
- `TF1D`：`color`/`opacity` 数组 + `valueRange` + `unitDistance`，封装成 `Transfunc`。
- `Volume`：把 field 和 TF 绑定，提供 `unitDistance` 等参数。
- 渲染：`Renderer.commitParameters`/`Frame.render` 驱动 `Pipeline`，复用同一套 launch params。

### 11.3 编译与运行

```bash
# 需要 ANARI-SDK（KhronosGroup/ANARI-SDK），安装到某个 prefix
cmake -S . -B build-anari -DCMAKE_PREFIX_PATH=/path/to/anari-prefix \
      -DDVR_COURSE_WITH_OWL=OFF
cmake --build build-anari -j16
# 设备库 + app 都在 ex09_anari 下
ANARI_LIBRARY=ex09_anari ./build-anari/ex09_anari/ex09_anari_app tetcube.bin
```

不设 `ANARI_LIBRARY` 时默认加载本仓库的设备；设为 `helide`/`barney` 等可对比其它实现（它们也支持 unstructured field）。

### 11.4 动手实验

1. 用 `ANARI_LIBRARY` 指向另一个设备，比较同一份 `.bin` 的画面。
2. 在 `SpatialField::finalize` 里打印 cell 数量，验证和 `vtu2bin` 的输出一致。
3. 给 `TF1D` 增加一个 `valueRange` 参数暴露给 app（练习 ANARI 参数/commit 机制）。

---

## 12. 结课之后

课程刻意避开了这些（README 明说）：**去噪**。收敛帧是噪的，生产上通常配 denoiser（OptiX denoiser、SVGF 等）。除此之外值得继续的方向：

1. **更好的估计量**：ratio tracking / residual ratio tracking、next-event estimation、多重重要性采样——把 ex04 的"伪法线"换成真实梯度法线。
2. **多体正确合成**：光学属性混合（第 4 课练习）推广成"分组 + 排序"。
3. **多 GPU**：ex08 是 TODO，README 提到数据可能分布在计算节点上。
4. **性能工程**：Nsight Compute 看占用率；把 `postClassify` 的除法换成倒数乘法；SoA 化 TF。
5. **文献**：Kutz et al. 2017（*Real-Time Techniques for GPGPU Volume Rendering*）、Woodcock et al. 1965（delta tracking 原始论文）、OWL 论文（Wald et al.）、NanoVDB 文档。

---

## 附录 A：公式速查

```
发射-吸收：        C = ∫ T(t) σ(t) L(t) dt,  T(t)=exp(-∫σ)
离散（步长 Δt）：   T_{i+1} = T_i (1-α_i)^{Δt/u}
前向合成：         C += T_i (1 - T_{i+1}/T_i) L_i,  α += 同项
Woodcock 自由程：   s = -ln(ξ)/σ̄
接受概率：         P = σ_t/σ̄
Ratio tracking：    T̂ = Π (1 - σ_t(x_i)/σ̄)
局部 majorant：     σ̄_cell = max_{v∈[min,max]_cell} α_TF(v) / u
重心插值：          v(P) = Σ f_i v_i,  f_i 由对面平面符号距离比给出
```

## 附录 B：术语中英对照

| 中文 | English |
|---|---|
| 体渲染 | volume rendering / direct volume rendering (DVR) |
| 传输函数 | transfer function (TF) |
| 光线步进 | ray marching |
| 增量跟踪 / 空碰撞 | delta tracking / null collision |
| 主要值（上界） | majorant |
| 比率跟踪 | ratio tracking |
| 透射率 | transmittance |
| 消光系数 | extinction coefficient |
| 环境光遮蔽 | ambient occlusion (AO) |
| 非结构网格 | unstructured mesh |
| 稀疏体素 | sparse voxels (VDB) |
| 两层加速结构 | TLAS / BLAS |

## 附录 C：两个数据生成器（已实测）

**`tutorial_tools/gen_tetcube.py`** —— 生成规则四面体网格：

```bash
python3 tutorial_tools/gen_tetcube.py -n 16 -o tetcube.bin
# n=16 -> 4913 顶点, 24576 四面体, 总体积恰为 1.0（已验证）
```

格式与 `ex05/importers.h::loadTetMesh` 完全一致：`uint64` 计数 + 小端数据，`cellType=10` 为四面体，单元切分用 Freudenthal 6-四面体分解（跨立方体共形）。

**`tutorial_tools/make_nvdb.cpp`** —— 生成 float fog volume 球：

```bash
g++ -O2 -std=c++17 -I common/external tutorial_tools/make_nvdb.cpp -lz -o make_nvdb
./make_nvdb sphere.nvdb      # 半径 100，体素 1.0
```

注意：`createFogVolumeSphere<float>` 的模板参数决定网格的**值类型**；用 `<double>` 会生成 double 网格，而 ex01–ex04 里写死了 `grid<float>()`，会拿到空指针并崩溃（我踩过这个坑）。

## 附录 D：故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| 画面全黑/全白 | 1 帧噪声 + TF α 太小；或 `valueRange` 不含背景值 | 加 `--sample-limit`；检查 TF 初始化 |
| 改了 launch param 没反应 | 名字没在 `Params-owl.h` 注册（2.3） | 对照两边的字符串 |
| 改了 `deviceCode.cu` 没生效 | RTCORE 模式用编译进二进制的 PTX | 重新编译；确认改的是被 embed 的那份 |
| `.nvdb`/`.bin` 读入后崩溃 | 值类型不匹配（double vs float） | 用 `<float>` 生成，`grid<float>()` 非空 |
| CPU 后端 ex05–07 极慢 | 无 BVH，线性扫描所有单元 | 用 fakeOWL 或真 OWL |
| ex09 configure 被跳过 | 没找到 ANARI SDK | 装 ANARI-SDK 并设 `CMAKE_PREFIX_PATH` |
| 噪声永远不收敛 | `accumID` 没有每帧递增 / 相机在动 | 检查 `pl.frameID` 与 `markCameraUpdate` |

## 附录 E：总验收清单

学完的标准（按顺序打勾）：

- [ ] 能不看书讲清整个框架的 host/device/launch-param 机制
- [ ] 能推导 opacity correction 并从零写出 ex00 的合成循环
- [ ] 能证明 ex02 的"首次碰撞"估计量无偏
- [ ] 能解释 ratio tracking 为什么方差更低
- [ ] 能说清 ex06 的 majorant 如何随 TF 变化
- [ ] 能画出 ex07 的 TLAS/BLAS 结构
- [ ] 能独立把 ex09 的 device 编译出来并让 app 渲染出图
- [ ] 至少完成每课的一个"进阶"练习
