# snow · 听雪

[灯火小镇](https://zzz10zz.github.io/snow/) · [雪松小径](https://zzz10zz.github.io/snow/#pines) · [冰湖晨光](https://zzz10zz.github.io/snow/#lake) · [静夜长桥](https://zzz10zz.github.io/snow/#bridge) · [林中木屋](https://zzz10zz.github.io/snow/#walk) · [雪夜街景](https://zzz10zz.github.io/snow/#snownight)

六处雪景都可在有限场地中行走，点左上角回到出发点。电脑上按 W、A、S、D 行走，拖动看向四周。手机和平板可用左下角的摇杆，滑动屏幕或轻点「体感」后转动设备；体感灵敏度已经调柔，并过滤了静止时的小幅传感器噪声。前四处另有「看实拍」按钮，可在摄影师拍摄的位置原地环顾。三维散步需要 WebGL 2。若页面仅能原地环顾，请使用允许硬件加速的浏览器打开。

第六处「雪夜街景」是原创三维城市雪夜：宽阔积雪道路、弯臂路灯、雪覆行道树、护栏、远处楼群与停放车辆，保留用户视频里的橙色灯光和大雪氛围，并叠加实时飘雪与声景。

「氛围」面板可同时调节雪量、风力与远雾；右下角设置可切换自动 / 高清 / 流畅画质、调节总音量 / 环境声 / 脚步声，并选择是否为保存的照片添加水印。设置会自动记住。点击「声音」后，场景会合成风声、远处钟声、木屋炉火、桥下流水、湖面冰裂、树枝轻响与雪地脚步等声景，并随位置和朝向改变。

按 1 至 6 切换地点，按 0 返回起点，按 P 保存照片；H 隐藏界面，M 开关声音，F 全屏，? 打开设置。触屏可双指缩放。等待几秒工具栏会自动淡出，轻点画面即可唤回。

## 场景与声音

- 部分近景针叶树由 Blender 5.3 建模并导出为 glTF：程序化枝干骨架、分层枝叶卡片与真实体积的积雪造型；桌面与移动设备使用不同细节级别。
- 雪地使用 2K 漫反射、法线与 ARM 贴图，木屋烟囱带动态烟尘，行走时有轻微呼吸白雾。
- 「雪夜街景」按用户提供视频中的道路、标牌、路灯、护栏和车辆相对位置重建，并用 Blender、程序几何和原创 360°远景延展。视频仅用于布局与色彩参考，没有直接复用视频帧或图库照片。
- 环境声全部在浏览器本地合成：风声沿视角环绕，木屋炉火与桥下流水按位置和距离衰减，另有钟声、猫头鹰、枝条弯曲、落雪和冰裂等偶发声音。

## 素材说明

三维场地是为本项目创作的虚构空间，采用 Blender 建模、程序建模、照片材质、2K PBR 纹理和实时降雪。街道、桥梁、木屋、路灯、近景针叶树、脚印、烟尘与合成环境声为本项目制作。松树、枝叶与沿街房屋正面贴图由 AI 生成。四处全景采用摄影师拍摄的静态球面照片，网页实时模拟降雪，并对颜色与光照做了调整。

以下素材均来自 [Poly Haven](https://polyhaven.com/license)，采用 CC0 授权。

- 灯火小镇由 Andreas Mischok 拍摄，[Blaubeuren Church Square](https://polyhaven.com/a/blaubeuren_church_square)
- 雪松小径由 Oliksiy Yakovlyev 拍摄，[Snowy Forest Path 01](https://polyhaven.com/a/snowy_forest_path_01)
- 冰湖晨光与雪林天空采用 Sergej Majboroda 的 [Winter Lake 01](https://polyhaven.com/a/winter_lake_01)
- 静夜长桥由 Sergej Majboroda 拍摄，[Night Bridge](https://polyhaven.com/a/night_bridge)
- 雪地材质由 Rob Tuytel 制作，[Snow 02](https://polyhaven.com/a/snow_02)
- 树皮材质由 Dimitrios Savva 制作，[Pine Bark](https://polyhaven.com/a/pine_bark)
- 木纹由 Dimitrios Savva 拍摄、Rico Cilliers 处理，[Weathered Brown Planks](https://polyhaven.com/a/weathered_brown_planks)

项目使用 Three.js r170，许可见 [THIRD-PARTY.txt](./THIRD-PARTY.txt)。方向数据只用于本机计算视角。
