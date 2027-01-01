<div align="center">

<img src="images/icon.svg" width="96" alt="Verso 图标">

# Verso

**胶片一站式自动化后期工具**

从扫描件到成片，在一个软件内完成

## [官网 verso.eljagi.com](https://verso.eljagi.com/)

[English](README.md) · 简体中文

[**下载**](https://github.com/ELjagi623/Verso/releases/latest) · [使用手册（PDF）](https://verso.eljagi.com/manual/Verso-Manual-zh.pdf)

</div>

[![Verso 整卷界面，18 张照片已完成切帧与去色罩](images/roll.webp)](https://verso.eljagi.com/)

Verso 将整卷负片的扫描件处理为成片。导入、切帧、去色罩、除尘与导出由同一条工作流完成。目前为公测阶段，全部功能免费使用。

> [!NOTE]
> Verso 为闭源软件，本仓库仅提供安装包。

## 下载

安装包可在官网 [**verso.eljagi.com**](https://verso.eljagi.com/) 或 [Releases](https://github.com/ELjagi623/Verso/releases/latest) 页面下载。

| 系统 | 要求 | 安装包 |
|---|---|---|
| Windows | Windows 10 或 11，64 位，Intel 或 AMD 处理器 | [`.exe`](https://github.com/ELjagi623/Verso/releases/latest) |
| macOS | macOS 13.4 或更高版本，Apple 芯片 | [`.dmg`](https://github.com/ELjagi623/Verso/releases/latest) |

首次打开需要联网下载模型，约 37 MB。此后可连续离线使用 3 天。公测期间无需激活码。

macOS 若提示无法验证开发者，请前往**系统设置 → 隐私与安全性**，点击**仍要打开**。两个系统的安装步骤详见[使用手册](https://verso.eljagi.com/manual/Verso-Manual-zh.pdf)。

## 功能

### 节点编辑器，整卷自动完成

后期的每一步都是画布上的一个节点。将照片来源、处理步骤与导出文件夹连接一次，此后每一卷自动处理并归档。

- 步骤可增减，也可调整顺序
- 每一步可自动衔接，也可等待确认
- 反转片自动跳过去色罩
- 项目文件夹按命名规则自动建立

![工作流编辑器，左侧为文件夹，右侧为处理步骤](images/workflow.webp)

### 自动导入

Verso 监视扫描仪的输出文件夹，并在相机卡接入后自动核对。发现新照片后即时提示，确认名称与胶卷即可开始处理。文件经复制并校验，原片不作修改。

### 在密度空间还原颜色

Verso 不对画面作简单反相，而是还原暗房印相的过程：逐张测定密度，逐层去除色罩，再沿相纸曲线印成正片。

| 负片 | 正片 |
|:---:|:---:|
| ![橙色的彩色负片，画面为江上的桥](images/negative.webp) | ![还原后的正片](images/positive.webp) |

<sub>Fujifilm Industrial 100，已在 Verso 中调整亮度与色彩</sub>

### 自动切帧

整条扫描件自动分割为单张，逐一对齐四条边并校正倾斜。置信度不足的画面会标记为需要核对。

![上方为整条扫描件，下方为切出的六张单张](images/frames.webp)

### 自动除尘，无需红外通道

直接在画面中识别灰尘、毛发与划痕。每处修补均可复核或撤销，遗漏处可使用画笔处理。

| 修补前 | 修补后 |
|:---:|:---:|
| ![天空中有一根毛发与多处白点](images/dust-before.webp) | ![修补后的同一片天空](images/dust-after.webp) |

### 简单模式与专业模式

简单模式提供七个滑块。专业模式增加印相参数、曲线与八色混色器，并支持 `.cube` 格式的 LUT。两种模式随时切换，已有调整保留，结果可应用到整卷。

<p align="center">
  <img src="images/simple.webp" width="240" alt="简单模式，七个滑块">
  &nbsp;&nbsp;&nbsp;
  <img src="images/pro.webp" width="240" alt="专业模式，直方图、印相参数与影调">
</p>

### 一次导出多种格式

用于分享的 JPG 与用于存档的 TIFF 可同时输出，分别写入对应的文件夹。另支持接触印相、分享图与胶片边框。

![导出面板，包含 JPG 与 TIFF 两项输出](images/export.webp)

## 自研模型

| 模型 | 用途 | 内部测试结果 |
|---|---|---|
| **Verso Bezel（方寸）** 1.0 | 裁切 | 41 张测试画面全部合格，四边误差均不超过 0.3 毫米 |
| **Verso Sable（拂尘）** 0.6.0 | 除尘 | 灰尘检出率 66.3%，上一代模型为 34.5% |
| **Verso Umber（丹青）** | 校色 | 试验版 |

Bezel 与 Sable 经过 JEPA（联合嵌入预测架构）预训练。测试方法与局限见[官网](https://verso.eljagi.com/#models)。

> [!IMPORTANT]
> Bezel 当前仅支持 135 全画幅。120、半格等画幅由规则算法切帧，建议逐张核对裁切框。

## 规格

| | |
|---|---|
| 胶片类型 | 彩色负片、黑白负片、反转片 |
| 导入格式 | TIFF、JPG、PNG、BMP、JPEG XL、PSD / PSB、HEIC、DNG 与主流相机 RAW |
| 导出格式 | TIFF、JPG、PNG、JPEG XL（无损） |
| 色彩空间 | sRGB、Display P3、Adobe RGB、ProPhoto RGB |
| 内存 | 最低 8 GB，推荐 16 GB |
| 显卡 | 无需独立显卡 |
| 界面 | 简体中文与英文，浅色与深色 |

## 隐私

切帧、去色罩、除尘与导出均在本机完成，处理过程中不上传照片。

## 更新与反馈

Windows 版在后台下载新版本，并在软件内完成安装。macOS 版请在此下载新版本，替换「应用程序」中的 Verso。

如需反馈问题或提出建议，请点击软件右上角的**反馈**，或[提交 Issue](https://github.com/ELjagi623/Verso/issues)。
