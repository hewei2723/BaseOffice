# 轻办公（BaseOffice）

[English](../README.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md)

[官方网站](https://office.lttac.cn/) · [版本发布](https://github.com/hewei2723/BaseOffice/releases) · [问题跟踪](https://github.com/hewei2723/BaseOffice/issues)

轻办公是面向 Android 和 HarmonyOS 的文档阅读与编辑应用，支持 Office 文档、PDF、电子书、Markdown 和源代码。应用在设备上解析文件并完成排版，支持离线阅读、全文检索和高亮批注。可编辑的内容包括 Word 段落、电子表格、纯文本和 Markdown。

轻办公支持直接读取旧版 Office 二进制格式（DOC、XLS、PPT），按原始版式呈现文档页面、工作表和幻灯片。打开文件无需预先转换格式，也无需安装 Microsoft Office 或 WPS。

本仓库用于发布安装包、记录版本变更和跟踪问题。轻办公为免费闭源软件，应用内无广告，阅读本地文档无需登录。

## 界面预览

| 首页 | 文件管理 | Excel 表格 |
| :---: | :---: | :---: |
| [![轻办公首页的最近文档列表](../media/appgallery/zh-CN/01-home.png)](../media/appgallery/zh-CN/01-home.png) | [![在轻办公中整理和查找文件](../media/appgallery/zh-CN/02-files.png)](../media/appgallery/zh-CN/02-files.png) | [![轻办公打开 Excel 路线规划表](../media/appgallery/zh-CN/03-office.png)](../media/appgallery/zh-CN/03-office.png) |

| 电子书阅读 | 批注与书摘 | 代码阅读 |
| :---: | :---: | :---: |
| [![轻办公阅读 EPUB 电子书《山间手记》](../media/appgallery/zh-CN/04-reading.png)](../media/appgallery/zh-CN/04-reading.png) | [![选中文字后打开批注与摘录菜单](../media/appgallery/zh-CN/05-notes.png)](../media/appgallery/zh-CN/05-notes.png) | [![轻办公中的源代码语法高亮](../media/appgallery/zh-CN/06-text.png)](../media/appgallery/zh-CN/06-text.png) |

## 安装

| 平台 | 最低系统版本 | 安装渠道 |
| --- | --- | --- |
| Android | Android 5.0 | [官网 APK](https://office.lttac.cn/) |
| Android | Android 7.0 | [Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office) |
| HarmonyOS | HarmonyOS 5.0 | [华为应用市场](https://appgallery.huawei.com/app/detail?id=cn.lttac.office) |

Android 应用包名为 `cn.lttac.office`，官网 APK 大小约为 4 MB。

## 旧版 Office 文档兼容性

轻办公从原文件中读取文字样式、图像位置和表格结构等排版信息，按文档原有布局显示内容。

| 格式 | 原始版式 | 编辑与保存 |
| --- | --- | --- |
| Word（`.doc`） | 「原版」视图按页显示段落、插图和表格，保留文字样式与分页 | 编辑段落后另存为 `.docx` |
| Excel（`.xls`） | 网格视图保留行列结构、单元格格式和工作表划分 | 编辑后另存为 `.xlsx` |
| PowerPoint（`.ppt`） | 逐页显示幻灯片，保留文字和图片在页面中的相对位置 | 仅支持预览和放映 |

Word 顶栏可在「原版」与「阅读」之间切换。「阅读」模式按屏幕宽度重新排版，适合调整字号后连续阅读。Excel 的卡片视图按记录展示字段名和对应值，可随时切回网格视图核对原表。

## 文件格式与功能

| 类型 | 文件扩展名 | 主要功能 |
| --- | --- | --- |
| Word | `.doc`、`.docx` | 原版与重排阅读、目录导航、正文搜索、段落编辑 |
| Excel 与分隔文本 | `.xls`、`.xlsx`、`.xlsm`、`.csv`、`.tsv` | 多工作表、排序与筛选、单元格编辑、行列操作。XLSM 仅支持只读预览 |
| PowerPoint | `.ppt`、`.pptx` | 缩略图导航、页面缩放、全屏放映、分步动画 |
| PDF | `.pdf` | 目录导航、全文搜索、文本选择与复制、高亮批注 |
| 电子书 | `.epub`、`.mobi`、`.prc`、`.azw`、`.azw3` | 目录、插图、脚注、全文搜索、阅读进度记录 |
| 帮助文档 | `.chm` | 目录导航、图文显示、全文搜索 |
| 纯文本与 Markdown | `.txt`、`.md`、`.log` | 文本编辑、TXT 章节识别、Markdown 表格与公式渲染、本地图片预览 |
| 源代码与配置文件 | `.py`、`.js`、`.kt`、`.json`、`.xml`、`.ini`、`.yaml` 等 | 语法高亮、行号、文本编辑 |
| 矢量图 | `.svg` | 离线渲染、缩放、背景切换 |

### 兼容性说明

- Excel 公式显示文件中保存的计算结果。轻办公不重新计算公式。
- PowerPoint 放映时会简化部分复杂转场，暂不播放嵌入的音频和视频。
- PDF 搜索和文本复制依赖文字层。纯图像扫描件需先进行文字识别（OCR）。
- 加密的 Word、Excel、PowerPoint 和 PDF 文件在输入正确密码后以只读方式打开。

## 文件管理与本地处理

轻办公可通过系统文件选择器打开本地文件，也可从文件管理器、邮件或即时通信应用的「用其他应用打开」菜单接收文件。首页按最近访问、文件夹和文件类型组织文档，支持按文件名及正文内容检索。

本地文档的解析、排版和搜索均可离线完成，应用不会将文档上传至服务器进行处理。检查更新以及克隆、拉取或推送远程 Git 仓库时需要网络连接。详见[隐私政策](https://liteoffice.hewei2723.workers.dev/)。

## 交流与反馈

- [加入微信交流群](https://office.lttac.cn/feedback/)，讨论使用问题、分享经验。
- 通过 [GitHub Issues](https://github.com/hewei2723/BaseOffice/issues) 提交缺陷报告或功能建议。

报告兼容性问题时，请提供设备型号、系统与应用版本、文件格式、复现步骤、预期结果和实际表现。涉及排版差异时，请注明页码、工作表或单元格位置，并在提交截图或示例文件前移除敏感信息。
