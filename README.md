# Christmas Express · 圣诞光环

一座戴在头顶的体素雪村，适用于 **VRChat PC**。两只系着红围巾的驯鹿踏过云海，小火车载着礼物穿过雪村。轻碰蝴蝶结，灯光沿轨道跑一圈，星雪从车窗旁扬起。

**[下载安装包 ChristmasExpress.zip](https://github.com/pcwl049/ChristmasExpress/releases/latest/download/ChristmasExpress.zip)** · [安装步骤](#安装) · [查看版本说明](https://github.com/pcwl049/ChristmasExpress/releases/latest)

<p align="center">
  <img src="preview/christmas-express.gif" width="768" alt="圣诞光环展开，火车点亮雪村，触碰后星雪绽放，最后收拢成一枚铃铛">
</p>

## 平安夜巡游

| 驯鹿踏雪 | 云海仰视 |
| :---: | :---: |
| [![两只驯鹿交错迈步，蹄下扬起星雪](preview/reindeer.webp)](preview/reindeer.webp) | [![从下方看分层的体素云卷逐格翻动](preview/clouds.webp)](preview/clouds.webp) |

## 全景与细节

| 光环全景 | 火车与蝴蝶结 |
| :---: | :---: |
| [![积雪、极光与环形铁路组成的圣诞光环全景](preview/overview.jpg)](preview/overview.jpg) | [![载着礼物的蒸汽火车驶过双铃蝴蝶结](preview/train.jpg)](preview/train.jpg) |
| **圣诞树与雪村** | **轨道下的云海** |
| [![后侧雪岛上的圣诞树、礼物和小屋](preview/village.jpg)](preview/village.jpg) | [![从下方看环形铁路、卷云和双丝带](preview/underside.jpg)](preview/underside.jpg) |

## 安装

准备好安装了 **VRChat Avatars SDK、Modular Avatar 和 NDMF** 的 Unity 工程。角色需要有 VRC Avatar Descriptor 和已映射 Head 骨骼的 Humanoid Animator，表情参数需留出 2 bits。

1. 解压 [ChristmasExpress.zip](https://github.com/pcwl049/ChristmasExpress/releases/latest/download/ChristmasExpress.zip)，双击 `ChristmasExpress-PC.unitypackage`，全部导入并等待编译完成。
2. 在 Project 窗口找到 `Assets/_Project/ChristmasExpress/圣诞光环.prefab`。把它拖到 Hierarchy 中带有 VRC Avatar Descriptor 的**角色根节点**上，作为直接子物体。保留「圣诞光环」原名，每个角色装一份。
3. 选中角色，打开 **Tools → 圣诞光环 → 安装与调整**，勾选「场景预览」，点击「聚焦光环」。按头发和耳朵的高度调整位置、大小，保存场景。

光环初始关闭。构建时会自动绑定头骨、添加表情菜单开关并合并动画。

**从 v1.0.0 升级**　导入新版安装包时勾选更新的模型和 Shader，沿用角色上已有的光环即可。

## 使用

- **开关**　在表情菜单打开「圣诞光环」。出场约 3 秒，关闭后火车带走灯火，最后一枚铃铛在约 1.9 秒的退场动画末尾消失。
- **触碰**　用手指轻碰前方蝴蝶结，灯光沿轨道跑一圈，火车亮灯，体素星雪扬起。自己和允许互动的好友都能触发。按住只触发一次，移开后再碰可再次触发。
- **预览**　在调整窗口点击「预览出现 → 触碰蝴蝶结 → 消失」，可在 Unity 里看完整效果。

## PC 性能

| 项目 | 光环用量 |
| --- | ---: |
| 三角面 | 95,032 |
| 普通网格 / 材质槽 | 3 / 3 |
| 贴图内存 | 16.88 MiB |
| 贴图与网格显存估算 | 25.18 MiB |
| PC 下载 / 解压净增（同一角色对照） | 5.58 / 25.23 MiB |
| 同步参数 | 2 bits |
| 位置约束 / 本地触碰接收器 | 1 / 1 |
| PhysBone / 粒子系统 / 实时灯光 | 0 / 0 / 0 |
