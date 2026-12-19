# IIIF Service Workbench

一套运行在 Windows 上的本地 IIIF 图像发布与标注工作台：把图片文件夹发布为 **Image API 2.0 Level 2** 资源，生成 **Presentation 2.1 / 3.0** Manifest，并集成 **SimpleAnnotationServer** 提供标注库与 Mirador 2 标注界面。

![IIIF 服务控制台](ui/preview.png)

> [打开交互式架构总览](https://jarviefu.github.io/IIIF-Service-Workbench/architecture.html)：查看 Service Workbench 与 Annotation Parser 如何衔接，以及标注数据如何进入关系分析（可缩放、可点击）。

## 功能

- **图像服务**：Image API 2.0 Level 2，支持任意区域、尺寸、90° 旋转、镜像、灰度/二值，支持 JPEG / PNG / WebP / TIFF
- **Manifest 生成**：按文件夹或单图生成 Presentation 2.1 / 3.0 Manifest 与 Collection
- **标注环境**：集成 SimpleAnnotationServer，提供 Mirador 2 界面，标注保存到 Apache Jena TDB
- **图形控制台**：选择图源、启停服务、查看运行状态，一键运行环境自检
- **Manifest 体检**：`iiif_probe.py` 读取 Manifest / `info.json`，输出题名、画布数、Range、版权与图像尺寸

## 环境要求

| 组件 | 要求 | 用途 |
|---|---|---|
| Windows | 10 / 11 x64 | 运行环境 |
| PowerShell | 7+（推荐） | 启停脚本与控制台调用 |
| Python | 3.10+ | 图像服务与脚本 |
| Pillow | 10+（建议 12.x） | 图像解码、裁切、缩放、格式转换 |
| Java | 11+（JRE 即可） | 运行 SimpleAnnotationServer |
| .NET Framework | 4.8+ | 仅图形控制台需要 |

不需要 Node.js、Maven 或 Gradle。

## 安装

- **便携包**：从 [Releases](https://github.com/JarvieFu/IIIF-Service-Workbench/releases) 下载 `IIIF-Service-Workbench-*-portable-win64.zip`，解压到任意目录即可。包内已含标注服务所需的 `sas/simpleAnnotationStore.war` 与 `sas/dependency/jetty-runner.jar`。
- **源码**：克隆仓库后，另行准备上述两个上游运行包（获取方式见 [`sas/README.md`](sas/README.md)），并安装 Python 依赖：

```powershell
pip install pillow
```

## 快速开始

1. **启动服务**：双击 `IIIF服务控制台.exe`，在界面中点【启动】；或在 PowerShell 7 中运行：

```powershell
.\start-image.ps1     # 图像服务，默认 8182
.\start-sas.ps1       # 标注服务，默认 8888（前台运行，Ctrl+C 停止）
```

2. **打开页面**：
   - 图像服务：<http://localhost:8182/>
   - 标注界面：<http://localhost:8888/index.html>

3. **选择图源**：在控制台点击「选择文件夹…」，或编辑 `data/image-source.conf` 写入图片文件夹的路径。修改后需重启图像服务。

4. **在 SAS 中标注**：先索引一个 Manifest，再在 Mirador 2 中打开同一地址。

```powershell
$m = 'http://localhost:8182/manifest/demo-images.json'
Invoke-WebRequest -Method POST "http://localhost:8888/manifests?uri=$([uri]::EscapeDataString($m))" -UseBasicParsing
```

5. **停止**：`.\stop-services.ps1`，或在控制台点【停止】。

如果服务无法启动，先在控制台点「运行环境自检」，按报告中的 [失败] 项处理。

### 图源规则

- 每个一级子文件夹生成一个 Manifest，标题取文件夹名
- 根目录的图片另生成一个 Manifest
- 图片按文件名自然排序；支持 jpg / jpeg / png / tif / tiff / webp
- 未配置时使用 `data/demo-images` 示例图
- 增删图片后需要重启图像服务

单图模式：

```powershell
.\start-image.ps1 -ImagePath ".\path\to\image.tif" -Id scroll
```

> 当 `data/image-source.conf` 指向有效文件夹时，`-ImagePath` 会被忽略。

## 服务与接口

| 服务 | 地址 |
|---|---|
| 图像服务（Image API + Manifest） | <http://localhost:8182/> |
| SAS 标注服务（Mirador 2） | <http://localhost:8888/index.html> |

图像服务路由：

| 路由 | 内容 |
|---|---|
| `/` | 索引页 |
| `/collection.json` | Presentation 2 Collection |
| `/manifest/{key}.json` | Presentation 2 Manifest |
| `/manifest/{key}-v3.json` | Presentation 3 Manifest |
| `/iiif/2/{id}/info.json` | Image API 2.0 `info.json` |
| `/iiif/2/{id}/{region}/{size}/{rotation}/{quality}.{format}` | 图像请求 |

图像请求示例：

```text
http://localhost:8182/iiif/2/{id}/full/max/0/default.jpg
http://localhost:8182/iiif/2/{id}/100,200,600,400/800,/0/default.jpg
http://localhost:8182/iiif/2/{id}/square/300,/0/default.jpg
```

支持的参数：

| 参数 | 支持值 |
|---|---|
| `region` | `full` / `square` / `x,y,w,h` / `pct:x,y,w,h` |
| `size` | `full` / `max` / `w,` / `,h` / `pct:n` / `!w,h` / `w,h` |
| `rotation` | `0` / `90` / `180` / `270`，前缀 `!` 表示镜像 |
| `quality` | `default` / `color` / `gray` / `bitonal` |
| `format` | `jpg` / `png` / `webp` / `tif` |

服务声明 `profile: level2`，支持 tiles、预生成 sizes、CORS 与 `HEAD` 请求。

## 标注数据

- 标注以 Open Annotation / IIIF 2.0 形式保存（`resource` / `on`），不是 W3C 的 `body` / `target`
- Canvas 尺寸与图像像素尺寸一致，标注坐标使用 Canvas 坐标
- 标注库位于 `sas/data`（Apache Jena TDB）；备份时请先停止服务，再复制整个目录
- 引用某个区域使用 `{Canvas URI}#xywh=x,y,w,h` 的形式

## 辅助脚本

| 脚本 | 作用 | 示例 |
|---|---|---|
| `iiif_probe.py` | 读取 Manifest / `info.json`，输出题名、画布数、Range、版权、图像服务与尺寸 | `python iiif_probe.py <URL>` |
| `start-image.ps1` | 启动图像服务（可指定 `-Port`、`-ImagePath`、`-Id`） | `.\start-image.ps1` |
| `start-sas.ps1` | 启动 SAS（默认 8888） | `.\start-sas.ps1` |
| `stop-services.ps1` | 停止全部服务 | `.\stop-services.ps1` |

如果系统无法直接调用 `python`，可设置环境变量 `IIIF_PYTHON` 指向 Python 解释器，`start-image.ps1` 会优先使用它。

## 配置与数据

| 路径 | 内容 |
|---|---|
| `data/image-source.conf` | 图源文件夹路径 |
| `data/demo-images/` | 示例图片 |
| `sas/data/` | 标注库（Jena TDB） |
| `sas/tmp/` | Jetty 解包 WAR 的临时目录 |
| `logs/` | 运行日志 |
| `ui-scale.txt` | 控制台界面缩放 |

## 已知限制

- 默认只监听 `127.0.0.1`，无鉴权，CORS 为 `*`，不要直接暴露到公网
- 未做瓦片预切；`tiles` 为声明，按需计算
- Manifest 字段较精简，不包含 `Range`、`metadata`、`rights` 等，正式发布前按需补充
- SAS 版本较旧：Mirador 2、Open Annotation / IIIF 2.0，不支持 Content State
- 带 EXIF 旋转的 JPEG 建议先转正再发布

## 相关工具

标注 JSON 的解析、区域 URL / 裁切图与视觉关系分析由 [`IIIF Annotation Parser`](https://github.com/JarvieFu/IIIF-Annotation-Parser) 提供。

## 许可证

本仓库自写部分采用 **MIT License**，见 [LICENSE](LICENSE)。

第三方组件遵循各自许可证：[SimpleAnnotationServer](https://github.com/glenrobson/SimpleAnnotationServer)（Apache-2.0）、[Mirador 2](https://github.com/ProjectMirador/mirador)（Apache-2.0）、[Eclipse Jetty](https://www.eclipse.org/jetty/)（EPL-2.0 / Apache-2.0）、[Apache Jena](https://jena.apache.org/)（Apache-2.0）、[PrimeFaces](https://www.primefaces.org/)（Apache-2.0）、[Pillow](https://python-pillow.org/)（HPND）。`sas/simpleAnnotationStore.war` 为上游发布包原样使用，未修改其内部代码。

示例图片为自建测试页；用户提供的图片版权归各自权利人。IIIF 标志为 IIIF Consortium 的品牌资产，使用请遵循其品牌指南。
