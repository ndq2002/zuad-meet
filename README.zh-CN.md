<div align="center">

# ZUAD Meet（联展会议预约系统）

**企业级会议室预约平台 · PoE 门口预约屏 · 云端 SaaS 与离线私有化部署**

[English](README.md) · [简体中文](README.zh-CN.md) · [部署与激活指南](docs/DEPLOYMENT.md)

[![官方网站](https://img.shields.io/badge/官网-meet.uad360.com-0071E3?style=flat-square)](https://meet.uad360.com)
[![国际云端](https://img.shields.io/badge/国际云端-cloud.uad360.com-18A957?style=flat-square)](https://cloud.uad360.com)
[![中国云端](https://img.shields.io/badge/中国区加速-cn.cloud.uad360.com-0071E3?style=flat-square)](https://cn.cloud.uad360.com)
[![App Store](https://img.shields.io/badge/iPad%20%2F%20iOS-App%20Store-1D1D1F?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/app/id6843904162)
[![最新版本](https://img.shields.io/github/v/release/ndq2002/zuad-meet?style=flat-square&color=0071E3&label=最新版本)](https://github.com/ndq2002/zuad-meet/releases/latest)

<br />

<img src="assets/hero-family.jpg" alt="ZUAD Meet 产品家族" width="100%" />

</div>

---

> **仓库说明**：本仓库为 **ZUAD Meet 国际区官方安装包分发与产品文档中心**，仅存放产品介绍、部署指引与经过 SHA-256 校验的正式发布包（不含业务源码）。  
> **中国大陆用户**建议访问国内高速下载中心：[meet.uad360.com/downloads](https://meet.uad360.com/downloads/) 或中国区云后台 [cn.cloud.uad360.com](https://cn.cloud.uad360.com)。

---

## 核心优势

- **一眼即明的门口状态**：三态灯带联动（绿空闲 / 黄即将开始 / 红会议中），支持门牌现场快速预约、签到、延时与提前释放。
- **原生 Rust 高性能内核**：服务端静态内存占用低于 `30 MB`；Linux / iPad / Android / Windows 门口屏无浏览器臃肿开销，支持 7×24 无人值守运行。
- **云端 SaaS + 离线私有化同源**：首间会议室永久免费体验；既可按间订阅云端服务，也可使用 Docker 一体机 / Windows 安装包在纯内网 HTTP 环境部署（支持 8 位在线激活码与断网 `.lic` 永久授权证书）。
- **6 位配对码秒级上线**：后台生成 6 位配对码，门口屏输入即连，无需复杂网络或证书配置。
- **全生态日历与硬件联动**：双向同步 Microsoft 365 / Outlook、Exchange、Google Workspace、飞书、钉钉、企业微信；同时支持 12.2 英寸三色电子纸低功耗门牌与 AI 实时语音转写/会议纪要。

---

## 门口屏实机界面

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/door-available.webp" alt="空闲状态界面" width="100%" /><br />
      <sub><b>空闲可用 · 一键预约</b>（16:10 实机比例）</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/door-occupied.webp" alt="会议中界面" width="100%" /><br />
      <sub><b>会议中 · 倒计时与签到</b>（内置 10 套皮肤）</sub>
    </td>
  </tr>
</table>
</div>

---

## 硬件门口屏矩阵

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/hw-e32.jpg" alt="ZUAD E32" width="100%" /><br />
      <b>ZUAD E32</b><br />
      <sub>高性价比 10.1″ 门口屏 · PoE / Wi-Fi</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/hw-core.webp" alt="ZUAD Core H101A16A" width="100%" /><br />
      <b>ZUAD Core（H101A16A）</b><br />
      <sub>10.1″ RK3568 · 三面灯带 · NFC + PoE</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/hw-air.webp" alt="ZUAD Air H101A07A" width="100%" /><br />
      <b>ZUAD Air（H101A07A）</b><br />
      <sub>9.5mm 超薄 CNC 铝合金 · 玻璃墙专属</sub>
    </td>
  </tr>
</table>
</div>

---

## 国际区官方安装包下载（GitHub Releases 全球 CDN）

### 私有化部署服务端（自带 1 间体验房）

| 安装包 | 适用平台 | 体积 | 国际直链 |
|---|---|---:|---|
| **Linux Docker 一体机全量包**（零外网离线镜像） | Linux `x86_64` | 349 MB | [**下载 `.zip`**](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Linux-Docker-AllInOne-x64.zip) · [`.sha256`](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Linux-Docker-AllInOne-x64.zip.sha256) |
| **Linux Docker 离线增量升级包**（老客户升级专用） | Linux `x86_64` | 32 MB | [**下载 `.tar.gz`**](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Linux-Docker-DeltaUpgrade-x64.tar.gz) · [`.sha256`](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Linux-Docker-DeltaUpgrade-x64.tar.gz.sha256) |
| **Windows 一键服务端安装包**（内置 PostgreSQL + 托盘） | Win10/11 / Server 2019+ `x64` | 56 MB | [**下载 `.exe`**](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Server-Windows-x64-Setup.exe) · [`.sha256`](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Server-Windows-x64-Setup.exe.sha256) |

### 门口屏客户端

| 客户端 | 适用平台 | 体积 | 下载方式 |
|---|---|---:|---|
| **iPad / iOS 客户端** | iPadOS / iOS | App Store | [**App Store 官方下载**](https://apps.apple.com/app/id6843904162) |
| **Linux 门口屏原生客户端**（GTK4 + Rust） | Linux `x64` | 1.8 MB | [**下载 `.tar.gz`**](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Door-Linux-x64.tar.gz) · [`.sha256`](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Door-Linux-x64.tar.gz.sha256) |

👉 查看全部版本与校验摘要：[**GitHub Releases**](https://github.com/ndq2002/zuad-meet/releases) · 详细安装与激活步骤见 [**部署指南**](docs/DEPLOYMENT.md)

---

## 商务咨询与技术支持

- **产品官网与报价**：[https://meet.uad360.com/quote/](https://meet.uad360.com/quote/)
- **商务邮箱**：[andy@uad360.com](mailto:andy@uad360.com)
- **WhatsApp 直连**：[点击联系 Andy (@zuadcn)](https://wa.me/qr/OYJTW3CNII3JF1)
