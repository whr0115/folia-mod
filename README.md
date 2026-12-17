# folia-mod

Folia 社区自制模组（`.zip`）存放处，模组来自上游 QQ 交流群。设置 → 模组 → 模组市场 →「上游 QQ 交流群」分区会联网读取本仓库的 `catalog.json`，可一键安装下面的模组。

- 默认分支：`main`；本仓库不做构建、不跑 CI，只当文件存放处。
- 收录模组：**28 个**（均已核验含 `mod.json`，确认为 Folia 模组）。
- 新增模组：把 zip 传进来，并在 `catalog.json` 加一条（字段：`id` / `name` / `author` / `version` / `description` / `category` / `tags` / `signed` / `sizeKb` / `zip` / `updatedAt`），App 无需重打包即可检索到。

> 模组是可信代码、不是沙箱，启用后拥有 Folia 的完整权限。这些模组未经 Folia 官方审查签名，请只启用你信任来源的模组。

## 模组列表

| 模组 | 版本 | 作者 | 分类 | 压缩包 |
|---|---|---|---|---|
| 云缓存供应商 Cloud Cache Provider | 0.1.0 | furry-maimai-fork | 工具与增强 | `cloud-cache-0.1.0.zip` |
| 网易云音乐 | 1.0.0 | irtrdr | 音源 | `folium-netease-1.0.0.zip` |
| 换景 Scene Shift | 1.0.0 | furry-maimai-fork | 歌词样式 | `huanjing-1.0.0.zip` |
| 话语 Huayu | 1.3.18 | furry-maimai-fork | 歌词样式 | `huayu-1.3.18.zip` |
| 局域网一起听 | 1.6.0 | 空白 | 联网与协作 | `lan-together-1.6.0.zip` |
| 活字印刷 | 1.1.8 | furry-maimai-fork | 歌词样式 | `letterpress-1.1.8.zip` |
| LIZI 002 星际歌词 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-002-starfield-1.0.0.zip` |
| LIZI 010 余烬 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-010-embers-1.0.0.zip` |
| LIZI 031 CSS 立方体 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-031-cube-1.0.0.zip` |
| LIZI 067 电蚀刻痕 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-067-etch-1.0.0.zip` |
| LIZI 083 霜花结晶 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-083-frost-1.0.0.zip` |
| LIZI 099 生物荧光 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-099-bioluma-1.0.0.zip` |
| LIZI 510 积木字墙 | 1.0.1 | furry-maimai-fork | 歌词样式 | `lizi-510-blockwall-1.0.1.zip` |
| LIZI 552 烟雨江南 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-552-rainpavilion-1.0.0.zip` |
| LIZI 559 落日公路 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-559-highway-1.0.0.zip` |
| LIZI 563 体素街机 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-563-arcade-1.0.0.zip` |
| LIZI 604 黑色电影 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-604-noir-1.0.0.zip` |
| LIZI 617 水底教室 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-617-underwater-1.0.0.zip` |
| LIZI 621 末日高架 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-621-overpass-1.0.0.zip` |
| LIZI 628 纸页快闪 | 1.2.1 | furry-maimai-fork | 歌词样式 | `lizi-628-paperflash-1.2.1.zip` |
| LIZI 629 运动路径 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-629-motionpath-1.0.0.zip` |
| LIZI 631 星轨跟拍 | 1.0.0 | furry-maimai-fork | 歌词样式 | `lizi-631-startrack-1.0.0.zip` |
| 像素旅途 Pixel Journey | 1.0.0 | furry-maimai-fork | 歌词样式 | `pixel-journey-1.0.0.zip` |
| 失真频道 Signal | 1.0.0 | furry-maimai-fork | 歌词样式 | `signal-channel-1.0.0.zip` |
| 系统媒体桥 SMTC Bridge | 0.5.0 | furry-maimai-fork | 工具与增强 | `smtc-bridge-0.5.0.zip` |
| 音域回响 Sonic Resonance | 2.3.0 | furry-maimai-fork | 动态背景 | `sonic-bg-2.3.0.zip` |
| 文闪 | 2.0.1 | furry-maimai-fork | 歌词样式 | `wenflash-2.0.1.zip` |
| 摘星 Stargazing | 1.0.0 | furry-maimai-fork | 歌词样式 | `zhaixing-1.0.0.zip` |

## 模组简介

### 云缓存供应商 Cloud Cache Provider（0.1.0）

- 作者：furry-maimai-fork　分类：工具与增强　压缩包：`cloud-cache-0.1.0.zip`（87.3 KB）

把 Folia 的 AI 主题请求接到本地：先查 api.folia-ce.cn 的共享云缓存，命中直接返回；没命中再转发到你自己的 OpenAI 兼容上游，并把生成结果回传云端。

### 网易云音乐（1.0.0）

- 作者：irtrdr　分类：音源　压缩包：`folium-netease-1.0.0.zip`（21729.9 KB）

网易云音乐音源：扫码登录、搜索、播放、逐字歌词、曲库、云盘、听歌排行、每日推荐与私人 FM（带模式与场景）、探索页、歌单改动与听歌上报。桌面端经 main 入口工作线程里内嵌的 NeteaseCloudMusicApi Enhanced 请求，网页版发到部署者配置的 API 地址。在不带网易云的 Folia 上接管 netease 音源，沿用原来的登录。非官方第三方模组，取自 Folia 57964ac29，与 Folia 官方无关。

### 换景 Scene Shift（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`huanjing-1.0.0.zip`（933.8 KB）

Cloudy 律动「换景」的复古纸感组：横线纸、线场与剪报拼贴按歌词段落换景，一句词切成几镜，字词唱到时落进纸面。14 个参数可调（布景、转场、动势、流速、倒数、字号、纸背压痕、批注、页码、纸面小物、肌理、侧光、朱砂色、透明背景），五语言界面，跟随 Folia 的歌词时钟、字体、主题强调色与显示设置。

### 话语 Huayu（1.3.18）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`huayu-1.3.18.zip`（310.3 KB）

Zilux2 的「话语」歌词效果：整首歌是一段聊天记录，气泡逐句发进画面，逐字跟唱、头像、引用、撤回、拆句、会话栏与输入条全部来自上游真实舞台；30 种消息形状、4 种气泡质感、3 种入场/2 种出场、镜头跟随与推近、全部滑杆与头像图片均可调，五语言界面；新增 Folia 透明背景开关，关掉封面底与舞台底色，透出 Folia 自己的背景。

### 局域网一起听（1.6.0）

- 作者：空白　分类：联网与协作　压缩包：`lan-together-1.6.0.zip`（32.8 KB）

局域网一起听（lan-together）是 Folia 的局域网同步播放模组。同一 Wi-Fi 下，一台手机当主机，其他手机同步同一首歌、播放列表和播放进度；支持自动对齐、手动同步起播、随时接管主机。无需账号和公网，安装后从首页「一起听」创建或加入房间即可。当前版本 1.6.0。

### 活字印刷（1.1.8）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`letterpress-1.1.8.zip`（117.8 KB）

从 Aria 的「活字」提取的 Folium 歌词样式：金属铅字字盘、字模飞印、A/B 双纸页、逐字上墨、巨物压印与 30 种版式。

### LIZI 002 星际歌词（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-002-starfield-1.0.0.zip`（123.7 KB）

LIZI 形态「星际歌词」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 010 余烬（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-010-embers-1.0.0.zip`（149.1 KB）

LIZI 形态「余烬」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 031 CSS 立方体（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-031-cube-1.0.0.zip`（55.8 KB）

LIZI 形态「CSS 立方体」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 067 电蚀刻痕（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-067-etch-1.0.0.zip`（87.2 KB）

LIZI 形态「电蚀刻痕」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 083 霜花结晶（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-083-frost-1.0.0.zip`（114.0 KB）

LIZI 形态「霜花结晶」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 099 生物荧光（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-099-bioluma-1.0.0.zip`（94.4 KB）

LIZI 形态「生物荧光」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 510 积木字墙（1.0.1）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-510-blockwall-1.0.1.zip`（158.4 KB）

LIZI 形态「积木字墙」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 552 烟雨江南（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-552-rainpavilion-1.0.0.zip`（359.5 KB）

LIZI 形态「烟雨江南」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 559 落日公路（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-559-highway-1.0.0.zip`（327.4 KB）

LIZI 形态「落日公路」的 Folium 搬运版，保留形态自己的场景背景。

### LIZI 563 体素街机（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-563-arcade-1.0.0.zip`（445.3 KB）

LIZI 形态「体素街机」的 Folium 搬运版，保留形态自己的场景背景。

### LIZI 604 黑色电影（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-604-noir-1.0.0.zip`（349.8 KB）

LIZI 形态「黑色电影」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 617 水底教室（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-617-underwater-1.0.0.zip`（288.1 KB）

LIZI 形态「水底教室」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 621 末日高架（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-621-overpass-1.0.0.zip`（324.8 KB）

LIZI 形态「末日高架」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 628 纸页快闪（1.2.1）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-628-paperflash-1.2.1.zip`（194.7 KB）

LIZI 628「纸页快闪」的 Folium 搬运版（优化版）：保留正文报纸排版，中心词只比正文大一点；背景正文每 0.2 秒换一部分，帧率从约 1fps 提升到约 38fps。

### LIZI 629 运动路径（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-629-motionpath-1.0.0.zip`（290.6 KB）

LIZI 形态「运动路径」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### LIZI 631 星轨跟拍（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`lizi-631-startrack-1.0.0.zip`（358.1 KB）

LIZI 形态「星轨跟拍」的 Folium 搬运版，去掉黑底叠在宿主背景上。

### 像素旅途 Pixel Journey（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`pixel-journey-1.0.0.zip`（350.8 KB）

Zilux2 的「像素旅途」歌词效果：围巾小狐陪你踩过歌词，在落日海港、萤火森林、云上风车、霓虹雨巷、深海遗迹、星河彼岸六处像素风景间穿行；踩字冒险、像素爆破、世界漫游三种演出方式，以及立体镜头、逐字星雨/花瓣/浪花、散字粒子、复古扫描线与背景压暗。完整搬入上游真实渲染与全部 15 个参数（沿途风景与演出方式用 0..63 / 0..7 位掩码，0 为自动），新增透明背景开关（只保留像素歌词字与译文，透出 Folia 自己的背景），跟随 Folia 歌词时钟、字体、暂停/静态预览与五种语言界面（zh-CN / zh-TW / en / in / vi）。

### 失真频道 Signal（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`signal-channel-1.0.0.zip`（16256.8 KB）

Zilux2 的「失真频道」3D 歌词效果：Three.js 电视塔舞台、GLTF 模型与光学/Bloom 后处理、歌词分屏与故障切换、灯光样式、自动环绕镜头与换句撞击全部搬入；41 个上游参数全部可调，五语言界面；新增 Folia 专用透明背景开关：只留歌词电视与「01 ON AIR」牌，露出 Folia 自己的背景。

### 系统媒体桥 SMTC Bridge（0.5.0）

- 作者：furry-maimai-fork　分类：工具与增强　压缩包：`smtc-bridge-0.5.0.zip`（519.6 KB）

读取系统当前播放，把曲目、封面、进度和歌词推给 Folia 的 Stage API，让 Folia 跟随别的播放器显示歌词而不自己发声。Windows 用 SMTC，Linux 用 MPRIS，macOS 支持 Spotify / Music（AppleScript）；歌词源加入汽水音乐。播放器面板提供本曲延迟调整和手动搜索歌词。系统音频频谱已预留开关与增益，等待 Folia 上游开放模组写入接口。

### 音域回响 Sonic Resonance（2.3.0）

- 作者：furry-maimai-fork　分类：动态背景　压缩包：`sonic-bg-2.3.0.zip`（344.9 KB）

音域回响三维背景（默认从上方斜俯视）（自 Folia 社区版 sonic 像素级移植，上游 Mineradio sonic-topography，音频响应对齐 Wallpaper Engine 版 Sonic Topography v15）：发光柱地形由 8 个累积频段驱动，优先从原始频谱实时拆分，低频涟漪按节拍成簇扩散，漂浮方块随脉冲呼吸，配色跟随主题；轨道相机拖动转视角、双指缩放、双击回正，自动旋转水平角（默认关，可选顺/逆时针与 1–60°/秒，暂停时停下），陀螺仪视差（默认关）。调参：密度/幅度/范围/垂直/景深/发光/平滑/锐利，以及默认镜头俯角/水平角。three 随包 vendor。纯渲染端，无权限。

### 文闪（2.0.1）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`wenflash-2.0.1.zip`（712.7 KB）

与 Zilux2 同一套渲染引擎的「文闪」：整句链式排版、镜头跟唱、入场闪烁与纯色块/镂空、湿墨与印刷滤镜；Zilux2 文闪设置面板的参数全部搬入。背景默认半透明（露出宿主背景，保留黑边与镜头），可切完全透明；黑边可单独开关。

### 摘星 Stargazing（1.0.0）

- 作者：furry-maimai-fork　分类：歌词样式　压缩包：`zhaixing-1.0.0.zip`（647.6 KB）

Zilux2 的「摘星」银河歌词效果：银心星尘沿旋臂聚成歌词，可调银河配色、倾角、转速、亮度、飞行与成字时长、歌词大小、重点词与下一句；跟随 Folia 字体和封面色，新增透明背景开关，露出 Folia 自己的背景。界面支持五种语言。
