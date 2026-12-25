# GISBuddy · GIS看图王

[简体中文](README.md)　/　**English**　·　[Download for Windows](https://www.gisutils.cn/en/#download)　·　[Supported formats](https://www.gisutils.cn/en/#formats)　·　[WeChat](#wechat)

**GISBuddy** opens maps, survey files and engineering models on your Windows desktop. View an MXD with its source data without installing ArcMap, pick layers from a FileGDB folder, or zoom from an entire city to individual building footprints. Your local files stay on your computer.

https://github.com/user-attachments/assets/8ff3cc27-0acd-4f39-aa1e-c81c2f51e67f

**[Watch the film](https://github.com/lizuzheng/GISBuddy/releases/tag/film-90s)**　·　[Download the 90-second video](https://github.com/lizuzheng/GISBuddy/releases/download/film-90s/GISBuddy-90s-WeChat.mp4)　·　[Get the sample parcels](Parcels.zip?raw=true)

<details>
<summary>Find a scene · MXD, 6.4 million polygons, panoramas and 3D cities</summary>

| Time | What to watch for |
| --- | --- |
| 00:00 | See elevation in a LAS point cloud, then zoom in on a classroom door in a DXF floor plan. |
| 00:08 | Open an MXD map and toggle the transport layer to reveal an interchange and its road labels. |
| 00:18 | Zoom from the full extent of a 1.25 GB SHP with 6,403,794 polygon features down to individual building footprints. |
| 00:24 | Inspect road markings in an orthophoto, then look around Shanghai’s Bund in a panoramic photo. |
| 00:40 | Select a roof in an IFC model to see its properties, then orbit a SuperMap S3M building. |
| 00:50 | Fly through a 3D Tiles neighborhood and descend toward a pavilion in an OSGB scene. |
| 01:14 | Browse four screens of supported formats and services. Scan the WeChat code for product updates. |

The film combines screen recordings and rendered sequences. Some shots have been retimed. File sizes and feature counts describe the samples shown. Clip duration does not measure loading time.

</details>

## Where to start

| What you have | How to open it |
| --- | --- |
| MXD, FileGDB, SHP | Keep the data referenced by your MXD, select the entire <code>.gdb</code> folder, or place matching SHP, SHX and DBF files together. |
| Imagery and panoramas | Zoom in on road markings in a GeoTIFF. Switch to panorama mode for a 2∶1 spherical photo wider than 1,024 pixels. |
| CAD, BIM, point clouds | Inspect DWG and DXF layers, explore IFC and RVT models, and color LAS points by elevation. |
| 3D scenes | Start with the root <code>tileset.json</code> for 3D Tiles, or browse OSGB and SuperMap S3M scenes. |

GISBuddy runs on 64-bit Windows 10 and 11. The Lite edition downloads a component the first time you view a Revit model in 3D. The Full edition includes it for offline use.

## Which side of the road is the school on?

[Download the sample](Parcels.zip?raw=true), extract the archive and open <code>Parcels.geojson</code>. This fictional dataset uses local coordinates. Leave the online basemap off.

![Three independent examples showing parcel A-17, a DXF campus plan, and a LAS point cloud of a bridge](gisbuddy-demo.webp)

Select the parcel layer and press **Ctrl + T** to open the attribute table. Find `A-17` in the `Parcel` column. Its `LandUse` value is `School`. Double-click the row to locate the school site on the map. Select `A-18` and the highlight moves across the road to the warehouse site.

The campus DXF and bridge LAS are separate fictional examples. The archive contains only the sample parcels.

## WeChat

<p><img src="wechat-qr.webp" width="188" height="188" alt="QR code for the GISBuddy WeChat Official Account"></p>

For product updates, viewing tips and support, scan the code in WeChat or search for **GISBuddy** under Official Accounts.

[Product website](https://www.gisutils.cn/en/) · [Support by email](mailto:gisbuddy@qq.com) · **gisbuddy@qq.com**

## Film credits

- [Shanghai Bund](https://polyhaven.com/a/shanghai_bund), a panoramic photograph by Greg Zaal, courtesy of Poly Haven. [CC0](https://polyhaven.com/license).
- The SuperMap S3M sequence uses the [CBD sample from SuperMap/s3m-spec](https://github.com/SuperMap/s3m-spec/tree/462cf06b95857fe2410dce9aecbfd8e4c16e84fc/S3M_SDK/S3M_JS/data/CBD), released under the [Apache License 2.0](https://github.com/SuperMap/s3m-spec/blob/462cf06b95857fe2410dce9aecbfd8e4c16e84fc/LICENSE). The shot shows the main building geometry available in the sample.
