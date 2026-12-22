# 樱校 3D 制作指南

## 服装与发型的制作

### 1. 软件准备

- **引擎-Unity**

  - **版本： 2022.3.14f1c1（请遵守版本限制）。**
  - 制作樱花校园商品必须安装该软件
  - 下载安装：请访问[Unity官网](https://unity.cn/releases/full/2020)并安装UnityHub，并且在官网中搜索引擎版本：Unity 2022.3.14f1c1版本进行安装

    <video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-001.mp4"></video>
  - 下载并解压樱花校园项目工程文件，前期可用于观察美术效果，中后期进行服装绑定验证和输出prefab文件时需要

  [下载 ssimulator-art-creator_v1.0.20_full.zip](https://arkimg.ark.online/ssimulator-art-creatorv1.0.20.zip)

  - 如果在前期安装时没有安装Android Build Support 跟 iOS Build Support，可以在打开工程后，下载并安装Android Build Support 跟 iOS Build Support。如果在引擎安装阶段已经安装上述插件，则直接进入下一步。

    ::: warning 注意
    未安装对应的 Build Support 插件，可能导致商品上传失败。
    :::

  ![这张图展示了Unity编辑器内切换导出平台的操作指引](https://arkimg.ark.online/sakura-web-20261211-003-web.webp)
- **建模**

  - 3D建模其实不限制任何工具，比如3DMax, Maya, blender等3D软件均可，但是最终绑定完输出的FBX最好是从3Dmax2019导出
  - **版本参考：Max2019 (请遵守版本限制)**
  - 我们是以3DMax制作示意的，但是也会指导其他软件导出的FBX导入max等相关步骤
- **图像编辑工具-SubstancePainter/BodyPaint 3D/Photoshop**

  - 不限制软件，最终输出图片文件即可

### 2. 选择商品类别

- 请确认目前樱花校园工作室支持的商品类别目录，选择需要制作的商品类别。

目前支持的商品类别如下：

1. 服装（必须包含上下装且挡住私密部位，官方建议：为更好的效果展示建议制作添加鞋子部分）
2. 发型（匹配裸模头部范围即可，不限制发型种类）

下面提供制作商品所需的标准文件和模版文件

- 服装绑定基础裸模下载

  - 服装绑定分别使用男女标准骨骼文件
  - 男性标准骨骼

    [下载 MobMan.FBX](https://arkimg.ark.online/sakura-campus-3d-guide-20260828-mobman.fbx)
  - 女性标准骨骼

    [下载 MobGirl.FBX](https://arkimg.ark.online/sakura-campus-3d-guide-20260828-mobgirl.fbx)
- 样例模版下载该样例是prefab文件，直接拖拽到引擎中，即可打开，该内容包含通用服装材质（创作者同学可以复制样例内的材质球赋予给自己的服装，移动到个人目录+更改命名+替换颜色贴图，Toon Ramp通道的公用贴图勿动。）

  - 女性服装样例//含发型发饰，（）

    [下载 MobGirl_NewBody_taofenmingbijia.unitypackage](https://arkimg.ark.online/sakura-campus-3d-guide-20260828-female-sample.unitypackage)

### 3. 制作规范

#### 单位设置

- 3dsMax单位设置：max单位设置均为厘米。

![操作截图](https://arkimg.ark.online/sakura-web-20261211-007-web.webp)

#### 命名规范

- 模型命名：（这里以女性为例，其他只需要替换“MobGirl”命名即可)资源命名长度不能超过45个字符例如：MobGirl_NewBody_xxxxxxxxx_xxxxxxx_xxxxxxxxx

  - 服装：MobGirl_NewBody\_\*\*（\*为ID号）\_\*\*（\*为资源名的拼音）
  - 头发：MobGirl_NewHair\_\*\*（\*为ID号）\_\*\*（\*为资源名的拼音）
  - 眼镜：MobGirl_NewGlasses\_\*\*（\*为ID号）\_\*\*（\*为资源名的拼音）
  - 发饰：MobGirl_NewHairAcc\_\*\*（\*为ID号）\_\*\*（\*为资源名的拼音）
  - 面具：MobGirl_NewMask\_\*\*（\*为ID号）\_\*\*（\*为资源名的拼音）
  - 翅膀：MobGirl_NewWing\_\*\*（\*为ID号）\_\*\*（\*为资源名的拼音）
  - 尾巴：MobGirl_NewTail\_\*\*（\*为ID号）\_\*\*（\*为资源名的拼音）

#### 面数规范

- 各分类的商品分类(Tris: Polygon最多个数)

| 部位 | 最大面数(含裸模) | 推荐面数 |
| --- | --- | --- |
| 服装 | Tris: 15000 | Tris: 12000 |
| 头发 | Tris: 8000 | Tris: 6000 |
| 眼镜 | Tris: 5000 | Tris: 2000 |
| 发饰 | Tris: 5000 | Tris: 2000 |
| 面具 | Tris: 5000 | Tris: 2000 |
| 翅膀 | Tris: 5000 | Tris: 2000 |
| 尾巴 | Tris: 5000 | Tris: 2000 |

PS:完整角色包含裸模，只要角色总面数未超，其他部件商品未使用的面数可以适当使用其他方面

#### 贴图规范

- 贴图命名：同模型命名一样即可；
- 贴图大小：最大1024\*1024，推荐512\*512；

头发统一按引擎工程文件提供的公用贴图

#### 3DMax/Maya/blender 资源命名文件规范

- 材质Shader命名：

  - 头发：Hair
  - 皮肤（裸模）：Body
  - 服装：ClothUpper，有多个服装材质时，通过数字后缀区分，如（ClothUpper，ClothUpper 1/ClothUpper_1，ClothUpper 2/ClothUpper_2  ......）
  - 道具 ：需求名的拼音即可

**材质数量：服装换色只能有2个区域，也就是2个ID/2个材质球，其他为不换色区域，裸模单独**

**换色区域使用的材质ID，必须为材质ID1和材质ID2，请合理设置材质ID的顺序。**

**需换色部分材质名必须为：ClothUpper，ClothUpper 1**

### 4. 模型、绑定教程示例

当有设计图进行制作或者自行设计，这里以设计稿进行制作：

![操作截图](https://arkimg.ark.online/sakura-web-20261211-008-web.webp)

以上图设计稿为例，需要制作帽子头发和衣服三个组成部分。

#### 头发示例

- 首先打开软件，导入官方提供的裸模，根据头部模型完成头发制作；
- 头发以体块或面的形式制作都可，下文以插片为例。这里使用3Dmax制作软件进行头发制作；
- 务必避免穿帮需个角度观察，用头发挡住镂空的部分；
- 如图四选择头发一键全展，因为使用的是共同材质和贴图，不需要单独制作贴图；
- 头发完成即可进行服装制作。

![这是Autodesk 3ds Max 2019的软件操作界面截图](https://arkimg.ark.online/sakura-web-20261211-009-web.webp)

| ![这是樱校3D制作指南里模型与绑定教程示例对应的卡通头部线框模型展示图](https://arkimg.ark.online/sakura-web-20261211-010-web.webp) | ![这是一张樱校3D制作的模型示例图](https://arkimg.ark.online/sakura-web-20261211-011-web.webp) | ![这张图是樱校3D制作指南里发型制作环节的操作演示界面](https://arkimg.ark.online/sakura-web-20261211-012-web.webp) |
| :---: | :---: | :---: |

#### 服装示例

- 根据裸模制作相应的服装即可,看不见的裸模请删除,注意关节线,关节线尽量要和裸模保持一致；

  ![这是樱校3D服装制作教程里的人体裸模参考图](https://arkimg.ark.online/sakura-web-20261211-013-web.webp)
- 如果制作的是裙子，需要把下体保持在腰线的位置,且内裤区域不动；

| ![这是樱校3D服装制作教程里的模型示例图](https://arkimg.ark.online/sakura-web-20261211-014-web.webp) | ![这张图是樱校3D服装制作教程里的裙子线框模型](https://arkimg.ark.online/sakura-web-20261211-015-web.webp) |
| :---: | :---: |

- UV正常按结构进行拆分摆放，以便绘制贴图；
- 如果是纯色展示就只需要按结构拆分UV，按颜色区域分离UV，直接填充色块即可，同一种颜色的UV可以摆放一起，到这一步UV完成就可以进行贴图绘制了，绘制软件没有限制，根据自身情况而定即可；
- 如图三，绘制完成储层一张TGA的完整图使用；

![这张图是樱校3D服装制作教程里的示例内容](https://arkimg.ark.online/sakura-web-20261211-016-web.webp)

![操作截图](https://arkimg.ark.online/sakura-web-20261211-017-web.webp)

- 3Dmax文件整理，首先区分好材质球，注意：一个商品就是一个部件，而一个部件只能允许一套UV，且2个换色，其他区域均为不可换色，同时换色功能的换色区域是把想换色颜色叠加贴图上，继而一个物件的贴图只能有一张，材质球可以分成有3个，
- 模型整理完成即可导出FBX。

| ![这张图是樱校3D服装制作流程的实操演示界面](https://arkimg.ark.online/sakura-web-20261211-018-web.webp) | ![这张图展示了Autodesk 3ds Max 2019软件的操作界面](https://arkimg.ark.online/sakura-web-20261211-019-web.webp) |
| :---: | :---: |

#### 绑定准备

- 关于其他软件制作的模型资源，储存一份3Dmax文件方式，以便制作动画部分
- 得到其他软件导出的FBX或者OBJ都可
- 双击打开3DMAX，导入文件，主要做的就是重置法线，shader命名。ID区分，光滑组区分，文件命名等

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-020.mp4"></video>

#### 服装绑定

**服装绑定**

绑定设置

设置顶点受骨骼影响：模型顶点受骨骼影响数需修改到≤2

![这张图是樱校3D制作指南中服装绑定环节的示例参考图](https://arkimg.ark.online/sakura-web-20261211-021-web.webp)

3ds MAX打开服装模型文件；

![这张图是3ds MAX软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-022-web.webp)

选取下图一元素，Ctrl+鼠标左键选择需要做布料的部分（图中套服装为例，裙子需要做布料，就单独拆分出裙子部分），点击2.Detach拆分出来，将拆分的文件依次按数字顺延命名即可。如：MobGirl_NewBody_XXX_001，MobGirl_NewBody_XXX_002；

| ![这是3ds Max软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-023-web.webp) | ![这是3ds Max 2019的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-024-web.webp) |
| :---: | :---: |

**拆分视频参考**

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-025.mp4"></video>

**服装绑定**

样例已女角色为例，点击File→Import→Merge，选择女角色骨骼MobGirl_NewBody点击Open打开  
点击All，选择OK即可；

| ![这是Autodesk 3ds Max 2019的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-026-web.webp) | ![这张图展示了樱校3D制作服装绑定步骤中的导入骨骼操作界面](https://arkimg.ark.online/sakura-web-20261211-027-web.webp) | ![这是3ds Max软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-028-web.webp) |
| :---: | :---: | :---: |

依次为两部分模型添加Skin，点击Add，选取所有骨骼点击Select，添加完毕后下图红框会出现所有骨骼信息，证明添加成功；

| ![这是3ds Max软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-029-web.webp) | ![这张图是樱校3D制作中服装绑定教程的示例](https://arkimg.ark.online/sakura-web-20261211-030-web.webp) | ![这是3ds Max软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-031-web.webp) |
| :---: | :---: | :---: |

选择模型点击Edit Envelopes（默认快捷键为1），勾选Vertices.然后就可以开始处理权重了；

鼠标右键呼出面板，点击Weight Tool Dialog打开权重面板；

| ![这是3ds Max软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-032-web.webp) | ![这是樱校3D制作指南中服装绑定步骤的操作示例图](https://arkimg.ark.online/sakura-web-20261211-033-web.webp) | ![这是3ds Max的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-034-web.webp) |
| :---: | :---: | :---: |

权重方面根据自己需要做的布料效果和人体结构来处理即可；

例如下图：选择模型，修改骨骼影响限制为2.

![这是Autodesk 3ds Max 2019的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-035-web.webp)

启用Edit Envelopes后点击关节处黑色封套，再选择自己需要控制到的模型点。数字越大受影响的权重越大，相反越小。（也可通过颜色判断，颜色越深越大，相反越小）；

| ![这是樱校3D服装绑定环节的3ds Max操作界面截图](https://arkimg.ark.online/sakura-web-20261211-036-web.webp) | ![这张图片是3ds Max软件界面中的服装权重绑定操作示例](https://arkimg.ark.online/sakura-web-20261211-037-web.webp) |
| :---: | :---: |

权重工具面板中文注释（供参考）；

![这张图是樱校3D制作指南的服装绑定教程里的权重工具面板界面](https://arkimg.ark.online/sakura-web-20261211-038-web.webp)

**服装导出：**

框选所有模型和骨骼，点击File→Export→Export Selected,选择自己的文件夹保存，命名统一为服装名称。例如：MobGirl_NewBody_taofenmingbijia\_### (###为创作者ID）；

FBX Export面板默认即可，模型导出无需勾选Animation；

| ![这是Autodesk 3ds Max 2018的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-039-web.webp) | ![这是Autodesk 3ds Max 2019软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-040-web.webp) | ![这是Autodesk 3ds Max 2018的FBX导出设置界面截图](https://arkimg.ark.online/sakura-web-20261211-041-web.webp) |
| :---: | :---: | :---: |

**导出参考视频**

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-042.mp4"></video>

#### 头发绑定

**创建骨骼**

- 打开头发模型文件，检查模型是否在中心点。选择层级，点击仅影响轴心点，红框部分坐标为0即可；

  ![这是3ds Max软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-043-web.webp)
- 点击创建选择Bone，根据模型样式创建头发骨骼，骨骼大小属性根据模型大小自行调整对齐。根骨骼命名为Bone_Root

| ![这是3ds Max软件的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-044-web.webp) | ![这张图片展示的是3ds Max软件中樱校服装与发型制作教程里的头发骨骼创建相关界面](https://arkimg.ark.online/sakura-web-20261211-045-web.webp) |
| :---: | :---: |

**创建参考视频**

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-046.mp4"></video>

- **头发绑点导出**  
绑定导出流程可参考服装绑定

**绑定参考视频**

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-047.mp4"></video>

### 5. 引擎配置

#### 引擎调试

- 模型-UV-贴图等都准备完成就可以进入引擎进行调试；
- 打开Unity Hub，在Unity Hub中加载工程文件，文件在文档开始位置

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-048.mp4"></video>

- 工程开启后，在Project目录下创建个人文件夹女性：男性：

  服装路径：Assets/MetaApp/Mod/CustomClothes/Girl

  发型路径：Assets/MetaApp/Mod/CustomHair/Girl

  服装路径：Assets/MetaApp/Mod/CustomClothes/Boy

  发型路径：Assets/MetaApp/Mod/CustomHair/Boy

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-049.mp4"></video>

![这是3D制作引擎的Project项目资源目录界面](https://arkimg.ark.online/sakura-web-20261211-050-web.webp)

- 文件夹命名和资源模型命名一致即可；

![这是樱校3D制作引擎的Project资源目录界面](https://arkimg.ark.online/sakura-web-20261211-051-web.webp)

- 选中模型FBX文件和贴图文件直接拖进引擎目标文件夹
- 选择FBX模型右键选择并点击：樱校中文功能入口-Setup模型，一键化自动配置模型材质贴图

![这张图是樱校3D制作中引擎配置步骤的操作界面](https://arkimg.ark.online/sakura-web-20261211-052-web.webp)

- 配置好材质贴图后，会在主文件目录中自动生成Prefab文件（例如：此处女性服装会在Assets/MetaApp/Mod/CustomClothes/Girl路径下生成同命名文件）

![这张图是樱校3D服装制作引擎配置环节的操作示例界面](https://arkimg.ark.online/sakura-web-20261211-053-web.webp)

- 把此prefab文件拖入到Scene中，可以对文件进行二次编辑。模型材质配置视频参考

  <video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-054.mp4"></video>

#### 布料配置

**设置示例**

- 点击需要制作布料效果的部件依次添加布料插件

![这是樱校3D制作里服装布料配置环节的Unity操作界面截图](https://arkimg.ark.online/sakura-web-20261211-055-web.webp)

![这是樱校3D制作指南服装发型引擎配置环节中布料配置步骤里的界面标识图](https://arkimg.ark.online/sakura-web-20261211-056-web.webp)

- 点击Create

| ![这张图是樱校3D服装布料制作教程的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-057-web.webp) | ![这是樱校3D服装制作流程中的Unity引擎操作界面](https://arkimg.ark.online/sakura-web-20261211-058-web.webp) |
| :---: | :---: |

![这是樱校3D制作指南服装发型制作板块的引擎布料配置环节里的功能按钮标识图](https://arkimg.ark.online/sakura-web-20261211-059-web.webp)

- 点击加号添加一个状态栏，点击⊙添加需要制作布料的模型 Merge Vertex Dusrabce参数:
- 设置合并顶点的距离,在此距离内合并顶点，并且忽略网格连接 Merge Triangle Distanc参数:
- 设置合并三角面的距离,合并时会考虑网格布线，将顶点设置在此距离范围内（根据需要的效果自行调节）；
- 调整完后点击Create.；

| ![这张图呈现的是樱校3D制作中服装布料配置的引擎界面](https://arkimg.ark.online/sakura-web-20261211-060-web.webp) | ![这是樱校3D制作指南中布料配置环节的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-061-web.webp) |
| :---: | :---: |

![这张图展示的是樱校3D制作流程中](https://arkimg.ark.online/sakura-web-20261211-062-web.webp)

- 点击⊙添加制作布料的模型，点开Start Point Selection，布料点默认状态为灰色；做刷点处理；  
绿色：受布料计算的粒子；  
红色：固定粒子,本身不会移动,主要作为移动粒子的锚点存在；  
灰色：无效粒子,不参与计算,可以减少性能消耗；  
刷点完成后点击End point Selection确认；

| ![这是樱校3D制作指南服装布料配置环节的Unity操作界面截图](https://arkimg.ark.online/sakura-web-20261211-063-web.webp) | ![这是樱校3D制作里布料配置环节的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-064-web.webp) |
| :---: | :---: |

- 根据裙摆长度样式添加碰撞体。长裙需要4个碰撞，点击+号添加四个碰撞槽。找到腿部骨骼添加碰撞体MagicaCapsuleCollider，打开碰撞显示。根据人体关节结构调节碰撞体轴向对齐。碰撞体大小长度根据模型调节匹配；

| ![这是樱校3D制作里服装布料配置的Unity操作界面](https://arkimg.ark.online/sakura-web-20261211-065-web.webp) | ![这是Unity引擎的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-066-web.webp) | ![这是樱校3D制作引擎的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-067-web.webp) |
| :---: | :---: | :---: |

- 碰撞体中文面板供参考；

![这是樱校3D制作里的魔力胶囊碰撞体配置中文参数面板](https://arkimg.ark.online/sakura-web-20261211-068-web.webp)

- 将碰撞拖入碰撞槽，碰撞器选项打勾；

| ![这是樱校3D制作里布料配置环节的Unity操作界面](https://arkimg.ark.online/sakura-web-20261211-069-web.webp) | ![这是Unity引擎的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-070-web.webp) |
| :---: | :---: |

#### 布料参数说明

选择布料预设，可以快速获得一个基础布料效果。

![这是樱校3D制作指南服装模块里的Unity引擎布料配置操作界面](https://arkimg.ark.online/sakura-web-20261211-071-web.webp)

- 根据服装需要的效果进行细节调试；
- Radius：粒子半径，用于粒子碰撞判断的大小；
- Start为整体布料从粒子起点开始的参数，end为粒子末端参数，curve为从起点到末端的参数变化曲线(其他参数中的Start,end,Curve都是同样效果,后续不在单独列举)；
- Mass：粒子质量，数值大小跟粒子位移距离关联。如下图二；
- 下图三，Gravity：重力，设置粒子的重力加速度（m / s），通用重力数值为-9.8.（可根据实际制作需要考虑是否勾选启用）；

| ![这是樱校3D制作指南里布料参数说明模块对应的功能参数调节界面](https://arkimg.ark.online/sakura-web-20261211-072-web.webp) | ![这是樱校3D制作指南里引擎配置板块的布料参数设置界面截图](https://arkimg.ark.online/sakura-web-20261211-073-web.webp) | ![这张图是樱校3D制作指南里引擎配置模块的布料重力参数设置界面](https://arkimg.ark.online/sakura-web-20261211-074-web.webp) |
| :---: | :---: | :---: |

- External Force：外力的影响，设置承受多少外力；
- Mass Influence：粒子受到重量影响的比例；
- Wind Influence：风力影响的比例。；
- Wind Random Scale：随机风力，值为0时，不在产生随机风力；
- 下图二，Drag：空气阻力，数值大小跟粒子运动衰减关联；
- 下图三，Max Velocity：最大粒子速度（m / s），设定粒子的最大速度移动；

![这张截图展示的是樱校3D制作引擎布料参数配置面板中的部分选项区域](https://arkimg.ark.online/sakura-web-20261211-075-web.webp)

![这张图片展示的是樱校3D制作指南中布料参数设置里的Drag（空气阻力）相关配置界面](https://arkimg.ark.online/sakura-web-20261211-076-web.webp)

![这张截图是樱校3D制作里布料引擎的Max Velocity参数配置界面](https://arkimg.ark.online/sakura-web-20261211-077-web.webp)

- World Influence：世界影响力，设定身体移动时粒子受到影响的程度；
- Influence Target：设置目标；
- Max Move Speed：最大移动速度；
- Movement Influence：运动影响，身体的运动对粒子的影响；
- Rotation Influence：旋转影响，身体旋转对粒子的影响；
- Reset After Teleport：设置是否在检测到角色瞬移时重置粒子位置；
- Teleport Distance：角色在一帧中的移动距离值为多少时判定为瞬移；
- Teleport Rotation：角色在一帧中的旋转角度超过多少度时判定为瞬移；
- Stabilization Time After Reset：用于重置粒子的时间；
- Distance Disable:布料禁用；
- Reference Object:测量距离的目标；
- Distance:生效距离；
- Fade Distance:淡入淡出效果；
- Clamp Distance:距离限制；
- Min Distance Ratio:最小距离比；
- Max Distance Ratio:最大距离比；
- Velocity Influence：惯性影响；

![这张图是樱校3D制作引擎里的布料参数配置界面](https://arkimg.ark.online/sakura-web-20261211-078-web.webp)

![这张图片展示的是樱校3D制作引擎里布料参数配置的界面局部](https://arkimg.ark.online/sakura-web-20261211-079-web.webp)

- Clamp Position：位移限制；
- Clamp Rotation:旋转角度限制；
- Restore Distance：距离恢复；
- Struct：结构连接，连接原始结构中的粒子；
- Struct Stiffness：
- Bend：从原始结构中再连接一个Struct型粒子；
- Bend Point：打开Bend结构连接；
- Bend Max Connection：一个粒子的最大弯曲连接数；
- Bend Stiffness：弯曲连接强度；

![这是樱校3D制作指南里引擎配置环节的布料参数设置界面截图](https://arkimg.ark.online/sakura-web-20261211-080-web.webp)

| ![这是樱校3D制作指南里服装发型引擎配置板块中的布料参数设置界面截图](https://arkimg.ark.online/sakura-web-20261211-081-web.webp) | ![这是樱校3D制作指南里引擎配置环节的布料参数设置界面截图](https://arkimg.ark.online/sakura-web-20261211-082-web.webp) |
| :---: | :---: |

- Near：忽略原始结构；
- Near Point：打开BNear结构连接；
- Near Max Connection:一个粒子的最大近连接数；
- Near Max Depth：执行近距离连接的粒子的深度范围（0.0-1.0）；
- Near Point Length：要链接的粒子之间的距离；
- Near Stiffness：接近连接强度；
- Velocity Influence：惯性影响；
- Restore Rotation：旋转恢复；
- Restore Power：粒子恢复的力度；
- Velocity Influence：惯性影响；
- Triangle Bend：三角面修复；

| ![这张图是樱校3D制作指南里服装发型引擎配置的布料参数设置界面](https://arkimg.ark.online/sakura-web-20261211-083-web.webp) | ![这张图是樱校3D制作指南里引擎配置环节的布料参数设置界面截图](https://arkimg.ark.online/sakura-web-20261211-084-web.webp) | ![这张图是樱校3D制作指南布料参数说明板块中的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-085-web.webp) |
| :---: | :---: | :---: |

- Collision：碰撞判断；
- Friction：摩擦系数；
- Penetration：渗透极限（碰撞体渗透）；
- Max Connection Depth：从起点开始设置应用渗透约束的参数的最大深度；
- Connection Distance：搜索粒子连接到的对撞机时，请指定其最大搜索距离；
- Penetration Distance：指定粒子可以穿透的距离；
- Moving Radius：指定粒子可以移动的最大半径，粒子只能在此半径的球体内部移动，该半径与最大穿透距离相邻；
- Penetration Ignore Collider List：指定要忽略的碰撞体；
- Rotation Interpolation：粒子旋转补偿；
- FIXED NON-ROTATION：固定不旋转；
- LINE AVARAGE ROTATION：线性平均旋转；

![这是樱校3D制作指南中服装发型引擎配置模块里的布料参数设置界面局部截图](https://arkimg.ark.online/sakura-web-20261211-086-web.webp)

![这是樱校3D制作指南中布料参数配置界面里的碰撞相关设置面板](https://arkimg.ark.online/sakura-web-20261211-087-web.webp)

![这张截图展示了樱校3D制作指南中布料参数配置面板的局部界面](https://arkimg.ark.online/sakura-web-20261211-088-web.webp)

- 调试完想要的效果后点击Create，并且通过CharaMake预览工具预览效果。

**布料插件视频参考**

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-089.mp4"></video>

#### 发型物理配置

将生成好的头发预制体文件拖入Hierarchy

![这张图片是Unity引擎的操作界面](https://arkimg.ark.online/sakura-web-20261211-090-web.webp)

选择头发文件添加物理组件，根据头发骨骼数量添加插槽数量，将骨骼放入插槽中。

![这张图片展示了Unity引擎内的组件配置栏界面](https://arkimg.ark.online/sakura-web-20261211-091-web.webp)

| ![这是Unity引擎的编辑界面截图](https://arkimg.ark.online/sakura-web-20261211-092-web.webp) | ![这张展示Unity引擎界面的图片](https://arkimg.ark.online/sakura-web-20261211-093-web.webp) |
| :---: | :---: |

- 点开Start Point Selection调试。这里物理计算粒子和服装布料粒子同理（**可参考布料制作**）。调试完想要的效果后点击Create。

  ![这是樱校3D制作指南里发型物理配置环节的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-094-web.webp)
- 配置完后点击Apply All保存，然后使用预览工具验收效果**发型物理视频参考：**

| ![这是樱校3D制作指南里发型物理配置环节的操作界面截图](https://arkimg.ark.online/sakura-web-20261211-095-web.webp) | ![这张截图展示的是樱校3D制作所用的Unity引擎操作界面](https://arkimg.ark.online/sakura-web-20261211-096-web.webp) |
| :---: | :---: |

  <video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-097.mp4"></video>

## 饰品的制作

注：软件准备、制作规范、基础裸模、换色制作与服装发型标准一致，详见服装发型篇教程；模型制作完成后，直接开始绑定吧

### 绑定及配置

**创建骨骼**

- 打开挂件模型文件，检查模型是否在中心点。选择层级，点击仅影响轴心点，红框部分坐标为0即可；

![操作截图](https://arkimg.ark.online/sakura-web-20261211-098-web.webp)

- 点击创建骨骼，根据模型造型走向去创建骨骼。创建骨骼时需要从多个方向对每节骨骼进行调整，以达到匹配模型的效果。匹配完成后如下图，接下来就是蒙皮绑定了。

  ![操作截图](https://arkimg.ark.online/sakura-web-20261211-099-web.webp)

  ![操作截图](https://arkimg.ark.online/sakura-web-20261211-100-web.webp)

  ![操作截图](https://arkimg.ark.online/sakura-web-20261211-101-web.webp)

**创建骨骼参考视频**

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-102.mp4"></video>

- **挂件绑点导出**  
绑定导出流程可参考服装绑定

**绑定参考**

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-103.mp4"></video>

挂件配置

静态

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-104.mp4"></video>

**动态**

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-105.mp4"></video>

## 商品的上传

### 效果预览页面检查及上传

服装/发型预览

- STEIP模型：导入模型后，右键setup模型生成预制体，自动检测可换色区域
- 选择预制体，右键选择并点击：选择上传资源，进入效果预览界面检查及上传

![这是樱校3D制作流程里的Unity操作界面截图](https://arkimg.ark.online/sakura-web-20261211-106-web.webp)

![这是樱校3D制作的效果预览界面](https://arkimg.ark.online/sakura-web-20261211-107-web.webp)

服装换色预览视频参考

<video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-108.mp4"></video>

- 检查皮肤换色

  ![这张图片是樱校3D制作指南中效果预览检查环节的CharaMake预览界面](https://arkimg.ark.online/sakura-web-20261211-109-web.webp)
- 检查无误后点击 **还原所有槽颜色** 恢复到默认状态

  ![操作截图](https://arkimg.ark.online/sakura-web-20261211-110-web.webp)
- 动画预览,切换预设动画，可以验收资源的动画表现。（注：选择好动画后，点击**播放**才会播放动画）

  <video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-111.mp4"></video>

发型预览

- 选择预制体，右键选择并点击上传，进入效果预览界面

| ![操作截图](https://arkimg.ark.online/sakura-web-20261211-112-web.webp) | ![操作截图](https://arkimg.ark.online/sakura-web-20261211-113-web.webp) |
| :---: | :---: |

- 调整坐标匹配发型位置，调整好后点击--**保存偏移到发型预制体**

  <video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-114.mp4"></video>
- 点击发型换色，检查效果是否符合预期，检查完毕后点击--**还原所有插槽颜色**

  <video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-115.mp4"></video>
- 切换动画，预览头发的动态效果

  ![操作截图](https://arkimg.ark.online/sakura-web-20261211-116-web.webp)

同步预览发型+衣服

1. 预览发型时，添加服装。（注：服装必须已经配置并验收完效果）

   - 把配置好的服装预制体拖入到更换身体后即可

     ![操作截图](https://arkimg.ark.online/sakura-web-20261211-117-web.webp)

     <video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-118.mp4"></video>
2. 预览服装时，添加发型（注：发型必须已经配置并验收完效果）

   - 把配置好的头发预制体拖入到--**更换发型**，并且点击应用后即可

     ![这是樱校3D制作的CharaMake预览操作界面截图](https://arkimg.ark.online/sakura-web-20261211-119-web.webp)

     <video controls preload="metadata" src="https://arkimg.ark.online/sakura-web-20261211-120.mp4"></video>

## 审核与规范

### 通用审核标准

[樱校验收服饰标准公开文档（持续更新）](https://meta.feishu.cn/wiki/K8gzwumd5ikqALkqVracGWYSnle)（带图公开审核文档持续更新中）

#### 1. 内容安全红线（商品本体、图片、文字均适用）

以下任一内容一律不合格（动漫、二次元、3D 与真人同标准，不因画风放宽）：

- **游戏偏向**：不符合樱校游戏和校园价值观的穿着内容
- **色情与性暗示**：性器官/性行为；刻意聚焦胸、臀、大腿内侧、裆部的特写；性暗示姿态（跨坐骑乘、撅臀、M 字开腿、半脱扯衣等）；性唤起表情（潮红、迷离眼、吐舌、高潮脸等）；擦边着装配合性化姿态；未露点但普通用户能明确产生性联想的，从严判定不合格
- **人物完整性与不良姿态**：只有独立肢体、无头身连接的画面；大尺度开腿（>120°）、臀部聚焦、手指向隐私部位、俯仰拍强调胸臀胯
- **着装观感**：露出可识别的内衣肩带/痕迹；偏肤色紧身、疑似未穿衣的表现
- **涉政宗教暴恐**：挑战政权、领导人/英烈形象、国旗国徽军警形象、敏感事件、邪教极端、血腥肢解、美化自残自杀等
- **涉侵华历史敏感元素**（服饰专项）：旭日旗、二战日军军装/军刀、战犯形象；美化军国主义/法西斯的图文符号；宣扬武士道暴力；日语等明显日方元素
- **违禁非法内容**：毒品、赌博诈骗、外挂修改器、非法武器、非法医疗金融等
- **价值观与人身攻击**：性别/性取向对立攻击、贬损外貌身材疾病出身等；烟酒、纹身、竖中指等不良导向画面
- **隐私与虚假信息**：身份证、银行卡等隐私信息、人肉搜索结果、诈骗信息

#### 2. 原创与版权

- 严禁盗用或剽窃他人作品
- 严禁未经授权商用：将动漫、游戏、影视角色的服化道妆资源用于售卖盈利，需 IP 方授权；有授权需主动告知授权信息
- 不止看 logo/标志：设计与 IP 标志性元素构成实质性相似（版型、贴图、颜色、视觉锚点一致）即判定为相似/侵权风险
- 禁止上架与自己或他人过去作品相似度极高的商品
- 同款资源不得换色重新上传
- 侵权责任：由创作者承担全部法律责任，233乐园有权追偿（含律师费、诉讼费等合理开支）

#### 3. 资源质量通用要求

- 与默认角色形象匹配，无变形位移、无错误穿插
- 完成度高：完成度极低、破损、粗糙模糊的半成品不予审核
- 不得超过制作教程规定配置（如修改肤色、面数超限）
- 已上线资源不得重复上线
- 低质量 AI 服装检测（详见验收标准文档 1.1.14-1.1.16）：贴图模糊或一边清晰一边模糊、纹理衔接杂乱、左右异常不对称的纯 AI 贴图；对默认角色模型修改较大；模型不对称（如同款鞋左右大小不一）、融化感强无结构 → 将以「疑似低质量模型或低质量AI」拒审

#### 4. 商品缩略图（UI 小 icon，全品类通用）

- **背景底色必须为默认的淡紫色预览颜色**
- 朝向统一为约 15° 向左
- 不可含文字
- 画面完整（无缺角）、与商品对应、不得夸大或 P 图
- 颜色与商品一致；不可变色商品颜色与默认穿戴一致
- 必须开启（黑色）描边
- 品类差异：服装须 T-pose、带鞋展示、不许有发型；发型仅展示饱满头部、脖子和少量衣服（长发可截至胸前）；饰品仅展示物品不出现人物

#### 5. 商品详情图（全品类通用）

- 数量 1\~5 张，至少 1 张；第 1 张自动作为用户端列表首图
- 格式：比例 1:1 / 16:9 / 9:16；支持 jpg/png/webp/gif；jpg/png/webp 超 200KB 会被压缩，gif 不得超过 200KB
- 与商品一致：画面主体必须为本商品，颜色与默认穿戴色一致，不得修图/滤镜夸大或改变款式、结构、长度
- 首图不得出现本商品及规范不允许的附加物（服装/发型上额外佩戴眼镜、发饰、面具、翅膀、尾巴，或改变肤色）
- 文字规则：不可出现文字、数字、链接与二维码等非游戏信息
- 注意：详情图不适用淡紫底、15°、T-pose 等小图icon标准

#### 6. 商品命名与创作描述

不得出现：与商品无关的名称或说明；扭曲、夸大商品性质；错别字和错误描述；与特定人物相关（公众人物、历史人物）；敏感话题文字；可能引发社会非议的文字；网页链接与长数字。

### 分类审核标准

#### 1. 服装

**1.1 样式合规**

- 必须包含上下装且遮挡私密部位，**必须制作鞋子**；官方建议添加鞋子以获得更好展示
- 禁做戴帽连帽衫；禁做体积过大的大服装（如落地欧式宫廷/大蓬蓬裙，开车、坐下会穿模）
- 领口：不过度低于双手腋下；严禁露乳沟、胸线、内衣轮廓；严禁深 V、大面积敞胸
- 肩背：严禁大面积露背；仅允许小范围单侧露肩
- 腰腹：严禁大面积裸露腰胯；短上衣须超过胸部再延长一部分，完整遮挡胸部
- 裙摆：不低于默认校服长度（约大腿 30%）；短裤同；裙类须有底裤（底裤不长于外裙，默认平视互动不暴露底裤）
- 其他禁忌：严禁透视布料、情趣风格、刻意凸显敏感曲线、内衣/底裤外露
- 服装不可携带眼镜、发饰、面具、翅膀、尾巴等饰品
- 男女同款不允许；情侣款也须有明显男女款式差别；相同商品不得男女一起上传

**1.2 物理**

- 裙装（含古装长裙）裙摆、飘带等长款部件须配置物理（造成严重穿模可不加）
- 紧身上衣+裤子/包臀裙可不携带物理；蝴蝶结、毛绒挂球等挂饰可携带物理
- 男主古装长袍须配置物理；男主常服可不携带
- 变色：最多分两部分材质变色，两部分变色区域不得重复，变色后美观；可使用不换色材质

**1.3 功能与互动测试**

- 走/跑/冲刺/飞行：物理正常，不露隐私部位
- 跳跃、高处掉落：裙摆不上折露隐私部位
- 坐姿（坐垫/教室椅/公园长椅）：裙子不上翘过多，手部位置正常
- 睡觉：服饰无异常展示；裙摆不上翘露出全部底裤（底裤过短或有缝需加长）
- 抱起/被抱起：姿势正常、服饰贴身无严重穿模
- 场景换装（游泳池/浴室/操场光圈）：换装正常无报错
- 轮廓功能、皮肤纹理（无色差、表面光滑）、阴影功能正常
- 肤色适配：换装后肤色可正常更改
- NPC 穿戴：性别匹配、效果与主角一致、变色/轮廓正常

**1.4 服装 UI 与详情图**

- UI：T-pose 带鞋、不许有发型、15° 向左、淡紫底、无文字、描边
- 详情图：首图须展示着装效果（含角色，半身/全身均可）；至少 1 张完整着装效果（含发型、角色、服装、鞋子、手）；不得只有独立肢体特写（聚焦腿/脚/躯干，手指美甲除外）

#### 2. 发型

- 与角色脸型、头型匹配，无穿插、无变形，造型美观
- **必须开启换色功能**；发色变色入口与功能正常
- 物理：过肩长发必须带物理；不超过脖子一半的短发可不带；配套发饰需带物理（发夹等小体积贴图可不带）
- 不可携带眼镜、发饰、面具、翅膀、尾巴等饰品
- UI：仅头、脖子和少量衣服（长发可截至胸前）、15° 向左、淡紫底、无文字、描边、颜色与默认穿戴一致
- 详情图：至少 1 张展示发型正面效果；不得截取不相关部位

#### 3. 饰品（眼镜、发饰、面具、翅膀、尾巴）

**3.1 资源与上传**

- 与人物角色正确搭配，无错误穿插；切换不同性别角色时物品位置正确
- **分类必须正确**：眼镜不可提交为头饰；【翅膀】类不可做成背饰（文字、书包、吉他等）；【发饰】类不可做头套等覆面道具
- 完成度高，半成品不予审核
- 动态饰品无奇怪抖动、动态效果合理
- 面数规范：眼镜/发饰/面具/翅膀/尾巴均为最大 Tris 5000、推荐 Tris 2000
- 换色功能需能看到明显的换色区域

**3.2 穿戴与功能检查**

- 四角色站立穿戴：默认女、默认男、小学生女、小学生男，位置正确、体积缩放不过大、无穿模
- 四角色位移穿戴：跟随人物移动无拉伸
- 翅膀飞行：穿戴翅膀飞行时能替换喷气背包、有加速功能，饰品正常跟随不位移
- 双人互动（被公主抱）：饰品无位移（穿模不影响判定）

**3.3 饰品 icon 与详情图**

- icon：无文字、完整无缺角、与商品符合、黑色描边、颜色与默认穿戴一致、**淡紫色默认预览背景**、仅展示模型不出现人物
- 详情图：至少 4 张，展示 4 个默认角色穿戴效果（无全身照要求），不穿模不错位；不得有奇怪特写或对展示无帮助的恶俗截图；默认发型穿戴不穿模；用自定义发型展示的，默认与自定义发型都须适配不穿模

### 常见的不可售卖商品案例_持续更新

- 戴帽在头上的连帽衫
- 体积过大影响游戏正常体验的大裙子
- 纯食物类资源不可作为饰品单独上传，如单一自然形态的水果和蔬菜等，需设计加工
- 单一面片、纯平面仅贴图类资源不可作为饰品单独上传
- 单独的文字、字母或数字
- 网络开源资源

## 质检、投诉举报与处罚

### 商城质检

**1. 周期性检测提审驳回率**

| 驳回率 | 处理 |
| --- | --- |
| <span style="white-space: nowrap;">超过 30%</span> | 驳回信息提醒 |
| <span style="white-space: nowrap;">超过 50%</span> | 检测是否存在 AI 低质量商品大规模上传（5 件以上，按《验收服饰标准》查验），如存在停审 7 天 |
| <span style="white-space: nowrap;">超过 80%</span> | 账号暂停审核，劝退学习处理 |

**2. 已上线作品定期抽检**

- 创作者须保留好源文件；抽检不合格将通知在规定时间内修改
- 规定时间内修改完成 → 正常上架
- 超期未修改完成 → 隐藏下架
- 拒不修改 → 劝退处理

**3. 高度相似商品三步处理**

判断标准：具备相似设计版型、贴图、颜色，视觉锚点（特色设计）一致即判为相似。

1. 首次：驳回商品并提示修改
2. 第二次：单独记录，通报审核停审 7 天
3. 第三次：关闭樱校创作者商品上传通道，所属账号已上架商品暂停售卖

### 投诉举报

- 一经举报核实存在抄袭或侵权：商品下架、收益冻结、限制权限；情节严重或多次违规者永久封禁设计师账号及关联游戏账号，并保留追究法律责任的权利
- 举报指引：可先联系创作者本人沟通，处理结果由创作者本人承担；不予处理可发举报邮件至 233Service@appshahe.com ；举报邮件需含：抄袭创作者的名字和 233 号、抄袭服装截图、举证内容

### 处罚公示_持续更新

- 暂无

## 创作者示范教程

- **樱校Maya服装教程已同步至B站：【【樱花校园模拟器Maya篇】全流程服装制作教程】** [观看视频](https://www.bilibili.com/video/BV1LD7567EM9/?share_source=copy_web)
- **樱校Blender服装教程已同步至B站：【【樱花校园模拟器Blender篇】全流程服装制作教程】** [观看视频](https://www.bilibili.com/video/BV1xkgC6fEKa/?share_source=copy_web)
- **樱校Blender发型教程已同步至B站：【【樱花校园模拟器Blender篇】全流程发型制作教程】** [观看视频](https://www.bilibili.com/video/BV169gC6HEby/?share_source=copy_web)

## 收益与结算

### 创作者收益
创作者可通过在樱校创作者商城上架并售出商品获得创作激励，具体计算方式如下：
税前创作激励（元）＝（玩家消耗的派对币数－退款对应的派对币数）÷ 100 × 0.95 × 0.2

### 对私结算（个人）

财务与管理-结算管理支持创作者每月发起一次提现至个人银行卡；需点击右上角-个人中心完成银行卡信息绑定，可提现金额达到500元，即可发起提现！

1. 点击右上角的【个人中心】，在【银行卡信息】中点击【编辑】，填写银行卡卡号和预留手机号，完成绑定。

   ![个人银行卡卡号和预留手机号填写位置](https://arkimg.ark.online/sakura-settlement-20261222-2.webp)

2. 进入【财务与管理】→【结算管理】，查看可提现金额。达到提现门槛后，点击【提现】。

   ![财务与管理菜单中的结算管理入口和提现按钮](https://arkimg.ark.online/sakura-settlement-20261222-1.webp)

### 对公结算（公司）

#### 企业认证与银行卡绑定

:::: warning 注意

完成企业认证后，**结算金额会清零**。请上传发票、结算单等材料，审核通过后，结算款才会转入数字钱包。

::::

1. 进入【个人中心】→【银行信息】，选择【企业】，填写并提交企业材料。材料必须真实有效，不可使用化名。

   ![选择企业开户类型并填写企业认证信息](https://arkimg.ark.online/sakura-settlement-20261222-3.webp)

2. 企业认证审批通过后，平台会发起合同签署流程。请留意短信或邮件中的签署通知，按提示签署合同。

   <img src="https://arkimg.ark.online/sakura-settlement-20261222-4.webp" alt="电子合同签署邀请短信示例" width="360" />

3. 签署完成后，返回【个人中心】→【银行信息】→【企业】，在【合同信息】中点击【下载合同文件】，即可下载已签署的合同。

   ![合同信息中的下载合同文件按钮](https://arkimg.ark.online/sakura-settlement-20261222-5.webp)

4. 填写贵司认证主体的银行卡信息进行绑定，手机号需填写企业认证中填写的联系人手机号。完成企业认证后，结算金额将清零，需将发票结算单等材料上传并审核通过后，才会充值到数字钱包内。

   ![企业银行卡卡号、开户行和预留手机号填写位置](https://arkimg.ark.online/sakura-settlement-20261222-6.webp)

#### 对公结算流程

1. 在【财务与管理】→【结算管理】中核对账单金额，点击【确认无误】，根据公司实际情况选择开票税率。若选择 **6%**，需向运营团队提交一般纳税人资质，供其审核。

   ![设置开票税率](https://arkimg.ark.online/sakura-settlement-20261222-7.webp)

2. 勾选账单，点击右上角的【提交结算材料】，上传发票、结算单等材料。**同一类型的账单可以批量提交，不同类型的账单需分开提交。** 提交后，请联系运营团队审核材料。

   ![提交结算材料窗口中的结算单和发票上传入口](https://arkimg.ark.online/sakura-settlement-20261222-8.webp)

3. 材料审核通过后，点击【提现】发起提现。

### 个人所得税计算说明

**关于个人所得税扣缴申报的通知**

2025年6月，国务院公布[《互联网平台企业涉税信息报送规定》（国务院令第810号）](https://fgk.chinatax.gov.cn/zcfgk/c100010/c5241238/content.html)，国家税务总局配套出台[《国家税务总局关于互联网平台企业为平台内从业人员办理扣缴申报、代办申报若干事项的公告》（国家税务总局公告2025年第16号）](https://fgk.chinatax.gov.cn/zcfgk/c100012/c5241472/content.html)及相关[解读](https://fgk.chinatax.gov.cn/zcfgk/c100015/c5241475/content.html)，旨在规范化、数字化税收监管，促进平台经济健康有序发展。基于上述文件的规定，从2026年1月1日起，口袋方舟对您从平台提现的收益预扣预缴税金时，将会改为按累计预扣法计税，相关税费将从您的提现金额中扣除。

*具体扣缴计算方式可参考下述链接*

*https://fgk.chinatax.gov.cn/zcfgk/c100012/c5194838/content.html*

### 提现说明

- 游戏内和个人中心的实名认证信息必须属于**同一人**。
- 收益通常在**每月上旬**结算，具体时间可能因结算量和节假日而调整。
- 樱校与其他游戏的收益结算时间不同。如果本月已先提取其他游戏的收益，请在次月再申请提取樱校收益。
- 如需接收提现通知，请扫描下方二维码添加飞书工作人员。

<img src="https://arkimg.ark.online/sakura-web-20261211-121-web.webp" alt="飞书工作人员联系二维码" width="160" />
