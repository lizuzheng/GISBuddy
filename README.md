# GIS看图王 · GISBuddy

**简体中文**　/　[English](README.en.md)　·　[官网下载 Windows 版](https://www.gisutils.cn/#download)　·　[支持格式与服务](https://www.gisutils.cn/formats/)　·　[微信公众号](#微信公众号)

收到一份 MXD、一整套航测成果，或是几百万个建筑轮廓？用 **GIS看图王** 在 Windows 上直接看本地文件。无需安装 ArcMap 就能查看 MXD 和配套数据，打开 FileGDB 文件夹还能按需选择图层、查看属性。

https://github.com/user-attachments/assets/8ff3cc27-0acd-4f39-aa1e-c81c2f51e67f

**[观看《从点到城》](https://github.com/lizuzheng/GISBuddy/releases/tag/film-90s)**　·　[下载 90 秒高清短片](https://github.com/lizuzheng/GISBuddy/releases/download/film-90s/GISBuddy-90s-WeChat.mp4)　·　[下载地块示例](Parcels.zip?raw=true)

<details>
<summary>按时间找镜头　·　MXD、640 万个面要素、全景照片和实景三维</summary>

| 片内时间 | 看点 |
| --- | --- |
| 00:00 | 按高程看 LAS 点云，再放大校园 DXF 图纸，找到教室门口。 |
| 00:08 | 打开 MXD，切换交通线图层，观察立交和路名的变化。 |
| 00:18 | 放大含 6,403,794 个面要素的 1.25 GB SHP，从全图看到建筑轮廓。 |
| 00:24 | 在正射影像上看清路面标线，再转动一张上海外滩全景照片。 |
| 00:40 | 点选 IFC 屋顶查构件属性，环绕超图 S3M 建筑。 |
| 00:50 | 沿 3D Tiles 街区推进，再从 OSGB 园区上空俯瞰楼阁。 |
| 01:14 | 分四页查看支持格式与服务，扫描右侧二维码关注 GISBuddy。 |

短片结合实机操作与渲染镜头，部分画面经过调速。文件大小和要素数仅描述演示样本，片段时长不代表实际加载时间。

</details>

## 收到不同的成果，先打开哪个文件？

| 手上的数据 | 从这里开始 |
| --- | --- |
| MXD、FileGDB、SHP | 保留 MXD 引用的数据，选择完整的 <code>.gdb</code> 文件夹，或把同名 SHP、SHX、DBF 放在一起。 |
| 正射影像、全景照片 | 在大幅 GeoTIFF 中放大道路标线。打开宽度超过 1024 像素、宽高比为 2∶1 的球面照片，切换到全景模式。 |
| CAD、BIM、点云 | 在 DWG、DXF 里分辨图层，在 IFC、RVT 中查看模型，在 LAS 中按高程看地形。 |
| 实景三维 | 从 3D Tiles 的 <code>tileset.json</code> 进入街区，或查看 OSGB、超图 S3M 场景。 |

本地文件无需上传。支持 64 位 Windows 10 和 11。轻量版首次查看 Revit 三维模型时需联网下载组件，完整版预装了该组件。

## 路口两边，哪块是学校？

[下载示例](Parcels.zip?raw=true)，解压后打开 <code>Parcels.geojson</code>。这是虚构的局部平面坐标数据，练习时无需加载在线底图。

![三个独立示例，分别展示 A-17 地块、校园 DXF 平面图和桥梁 LAS 点云](gisbuddy-demo.webp)

选中地块图层，按 **Ctrl + T** 打开属性表。找到 `Parcel` 为 `A-17` 的一行，读到 `LandUse` 为 `School`。双击该行，地图就会定位到学校用地。再选 `A-18`，高亮边界移到路对面的仓库用地。

图中还展示了独立的校园 DXF 和桥梁 LAS 虚构示例。下载包只包含本次练习用的地块。

## 微信公众号

<p><img src="wechat-qr.webp" width="188" height="188" alt="GISBuddy 微信公众号二维码"></p>

用微信扫码，或在「公众号」中搜索 **GISBuddy**，获取版本更新、看图技巧和客服支持。

[产品官网](https://www.gisutils.cn/)　·　联系邮箱 [gisbuddy@qq.com](mailto:gisbuddy@qq.com)

## 短片素材

- 上海外滩全景照片 [Shanghai Bund](https://polyhaven.com/a/shanghai_bund) 由 Greg Zaal 创作，来自 Poly Haven，采用 [CC0](https://polyhaven.com/license)。
- 超图 S3M 镜头取自 [SuperMap/s3m-spec 的 CBD 示例](https://github.com/SuperMap/s3m-spec/tree/462cf06b95857fe2410dce9aecbfd8e4c16e84fc/S3M_SDK/S3M_JS/data/CBD)，采用 [Apache 2.0 许可](https://github.com/SuperMap/s3m-spec/blob/462cf06b95857fe2410dce9aecbfd8e4c16e84fc/LICENSE)。画面展示样本中的建筑主体。
